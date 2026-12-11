# 大纲


1. **Tensor 的本质**:Engine + Layout,求值公式
2. **两类 Engine**:视图与拥有者,语义差异与约束
3. **SharedStorage 与对齐**:smem 缓冲区怎么组织
4. **动态共享内存**:先探测再申请的方法论
5. **索引、`_` 切片、`group_modes`**:取子张量的三件工具
6. **`dice` 与投影式 `local_tile`**:一个 tiler 服务 A/B/C
7. **坐标谓词四步法**:非整除边界

最后附速查表。

---

# 1. Tensor 的本质

```
Tensor<Engine, Layout>
tensor(c) = engine.begin()[ layout(c) ]
```

- **Engine** 回答"数据在哪":持有一个随机访问迭代器。
- **Layout** 回答"坐标怎么变成偏移"。

两者正交:同一个 Layout 可以套在 gmem 指针、smem 指针或寄存器数组上,同一块内存也可以用不同 Layout 去解释。后面所有切分、划分操作,本质上都是**只改 Layout、顺带平移指针**。

# 2. 两类 Engine:视图与拥有者

`make_tensor` 根据第一个参数自动分派:

|维度|视图 `ViewEngine<Iter>`|拥有者 `ArrayEngine<T,N>`|
|---|---|---|
|构造|`make_tensor(iter, layout)`,第一个参数可解引用|`make_tensor<T>(layout)`,显式给元素类型|
|内存归属|不拥有,只指向别处|内联分配在当前栈帧|
|落点|gmem / smem / rmem 指针均可|kernel 内即寄存器;放进结构体成员则是 smem|
|拷贝语义|**浅拷贝**,像裸指针,改副本会写穿原数据|**深拷贝**,像 `std::array`,逐元素复制|
|Layout 约束|静态、动态、混合都行|**必须纯静态**,长度 `N = cosize(Layout)`|

**要点:**

- 泛型函数传 Tensor 一律用 `Tensor&` 或 `Tensor const&`,否则拥有型张量会被整段复制。
- 拥有型张量要求纯静态,原因是寄存器数组的大小必须在编译期确定,GPU 上没有运行期变长的寄存器数组。违反时会在 `make_tensor` 内部 `static_assert` 报 "Dynamic owning tensors not supported"。
- 给裸指针包一层地址空间标签 `make_gmem_ptr / make_smem_ptr / make_rmem_ptr`。`copy` 据此在编译期校验并选择硬件指令(例如 gmem→smem 能否走 `cp.async`)。不加标签也能编译,但失去了这层派发与检查。

# 3. SharedStorage 与对齐

C++ 版没有运行期的 smem 分配器。惯用做法是把所有 smem 缓冲区收进一个 `SharedStorage` 结构体,整体作为动态 smem 的类型:

```cpp
template <class SmemLayoutA, class SmemLayoutB>
struct SharedStorage {
  ArrayEngine<half_t, cosize_v<SmemLayoutA>> A;
  ArrayEngine<half_t, cosize_v<SmemLayoutB>> B;
};
```

**对齐来源:** `array_aligned<T, N, Alignment = 16>` 用 `alignas`/`__align__` 保证首地址对齐,默认 16 B。

|场景|需要的对齐|
|---|---|
|128-bit 向量读写、`cp.async`(16 B)、`ldmatrix`|16 B(默认即可)|
|TMA(硬件要求 smem 起始地址对齐)|**128 B**,必须显式传第 3 个模板参数|

**方法论:** 对齐是"由最严格的硬件指令决定"的,换用更强的指令(从 `cp.async` 升级到 TMA)时要回头检查缓冲区对齐,不能默认沿用。

# 4. 动态共享内存:先探测,再申请

**原则:不要把某个架构的 smem 容量常数当作任意 kernel 的可申请上限。**

三个会让上限变小的因素:

1. **默认门限**:几乎所有现代架构单 block 默认上限是 48 KiB。超过必须在 host 端显式 opt-in:
    
    ```cpp
    cudaFuncSetAttribute(kernel, cudaFuncAttributeMaxDynamicSharedMemorySize, smem_bytes);
    kernel<<<grid, block, smem_bytes>>>(...);   // 第 3 个参数必须与上面一致
    ```
    
2. **驱动保留区**:每个 block 会被驱动扣除一小块保留 smem,真正可用的量体现在 `cudaDevAttrMaxSharedMemoryPerBlockOptin`,而不是每 SM 的物理总量。
3. **静态 `__shared__` 占用**:kernel 若还声明了静态 smem(如放在静态区的 mbarrier),实际约束为
    
    ```
    fattr.sharedSizeBytes + dyn_bytes <= MaxSharedMemoryPerBlockOptin
    ```
    

**探测流程:**

```
cudaDeviceGetAttribute  → PerBlock(default)、PerBlockOptin、Reserved、PerMultiprocessor
cudaFuncGetAttributes   → sharedSizeBytes(静态占用)
上限 = Optin − sharedSizeBytes
必要时二分 cudaFuncSetAttribute 验证
```

**经验关系**(在静态 smem 为 0 时):`Optin ≈ 每 SM 总量 − 每 block 保留量`。多级流水的 smem 需求(如 `sA + sB`)要按这个实际上限留出余量,而不是按理论容量去凑。

# 5. 取子张量的三件工具

**圆括号多维访问**:统一用 `T(i, j)`。`operator[]` 只接单个参数,多维必须包成 `T[make_coord(i,j)]`,工程上不用。

**`_` 切片**(对应 `slice`):

- 非 `_` 的坐标产生的偏移**累加进数据指针**;
- 只保留与 `_` 配对的模式,结果 rank 等于 `_` 的个数。

```cpp
sA(_, _, pipe)   // 3D 流水缓冲 (BLK_M, BLK_K, PIPE) → 第 pipe 级的 2D 子张量
```

**`group_modes<B, E>`**:把半开区间 `[B, E)` 内的模式打包成一层嵌套,**不动指针、不动数据**,只改结构。典型用途是把任意高维折叠成 `(CPY, Rest)`,方便统一写拷贝循环。

三者的共同点:都是**纯布局变换**,不搬数据。

# 6. `dice` 与投影式 `local_tile`

## 问题

GEMM 的问题空间是 `(M, N, K)` 三维,CTA 的 tiler 与坐标也是三维:

```
cta_tiler = (bM, bN, bK)
cta_coord = (blockIdx.x, blockIdx.y, _)
```

但 `mA:(M,K)`、`mB:(N,K)`、`mC:(M,N)` 各自只有两个模式。不想为每个矩阵手写一套 2D tiler 与 coord。

## 解法:`dice`

`slice` 与 `dice` 互补:

|保留哪些位置|剔除哪些位置|
|---|---|---|
|`slice(coord, t)`|与 `_` 配对的元素|与整数配对的元素|
|`dice(proj, t)`|与整数(如 `_1`)配对的元素|与 `X` 配对的元素(`X` 就是 `Underscore` 的别名,读作"叉掉")|

4 参数 `local_tile` 的定义就是同时对 tiler 和 coord 做 `dice`:

```cpp
local_tile(tensor, tiler, coord, proj)
  = local_tile(tensor, dice(proj, tiler), dice(proj, coord));
```

## 用法

|矩阵|Step|等效的 3 参数调用|结果|
|---|---|---|---|
|`mA:(M,K)`|`Step<_1, X, _1>`|`local_tile(mA, (bM,bK), (bidx, _))`|`(bM, bK, K/bK)`|
|`mB:(N,K)`|`Step<X, _1, _1>`|`local_tile(mB, (bN,bK), (bidy, _))`|`(bN, bK, K/bK)`|
|`mC:(M,N)`|`Step<_1, _1, X>`|`local_tile(mC, (bM,bN), (bidx,bidy))`|`(bM, bN)`|

**语义:** 同一个 CTA 坐标 `(bidx, bidy, _)` 被三个矩阵各取所需。A 忽略 `bidy`,所以同一行 `bidx` 的所有 CTA 共用同一份 A;B 忽略 `bidx`,所以同一列 `bidy` 的所有 CTA 共用同一份 B。

**方法论:** 写 GEMM 时只维护**一个** tiler 和**一个** coord,各矩阵通过 Step 投影出自己的视角,不要为每个矩阵手拆。

# 7. 坐标谓词:非整除边界

## 问题

`zipped_divide` 遇到不整除的尺寸会向上取整,尾块里的线程会解引用越界坐标,造成越界读写(UB)。

## 核心思想

> **让"坐标"跟着"数据"一起被切分。**

`make_identity_tensor(shape)` 构造一个"值等于坐标本身"的张量:

- 不占物理内存,内部是一个计数迭代器;
- `cS(m, n)` 直接返回坐标元组 `(m, n)`。

它也是 Tensor,所以可以用与数据**完全相同**的切分链来处理。数据张量上落在某个槽位的元素,在坐标张量同一槽位读到的就是它的全局坐标。

## 四步法

**① 建恒等坐标张量**

```cpp
Tensor cS = make_identity_tensor(shape(mS));
```

**② 对坐标做与数据完全相同的分块与分区**(铁律)

```
数据: mS → local_tile → gS    → partition_S → tSgS   (CPY, CPY_M, CPY_N)
坐标: cS → local_tile → cTile → partition_S → tScS   (同形状,每个槽位值为全局坐标)
```

**③ 用 `elem_less` 生成寄存器谓词**

```cpp
Tensor tSpS = make_tensor<bool>(shape(tScS));        // 形状纯静态,故可用拥有型张量
for (int i = 0; i < size(tSpS); ++i)
  tSpS(i) = elem_less(tScS(i), problem_shape);       // m < M && n < N,逐分量比较
```

CuTe **故意不给 `tuple` 重载 `<`**,防止与字典序、反字典序混淆。逐分量全部小于必须显式用 `elem_less`。

**④ 清零 + `copy_if`**

```cpp
clear(tSsTile);                          // 先把本线程负责的 smem 槽位置 0
copy_if(tiled_copy, tSpS, tSgS, tSsTile);   // 仅 pred 为 true 时才真正读写
__syncthreads();
copy_if(tiled_copy, tSpS, tDsTile, tDgD);   // 写回同理
```

先清零是为了让越界槽位里是中性值(例如 0),后续 MMA 累加时不会引入垃圾。

## 为什么好

- **单一切分逻辑**:数据和坐标走同一条链,不会出现两套索引公式不一致。
- **与布局无关**:blocked、raked、多层嵌套都适用,坐标自己跟着走。
- **谓词很小**:只是寄存器里的一组 bool,且只依赖坐标与 shape,可以在 prologue 一次算好,主循环复用。

## 向量化的前置约束

用打包向量拷贝(如 `UniversalCopy<uint128_t>`,一条指令 8 个 half_t = 16 B)时,要求:

- 连续维长度与行步长都能被向量长度整除;
- 首地址 16 B 对齐,单条指令不跨越边界。

行宽为奇数(如 509 个 half_t,第 1 行偏移仅 2 B 对齐)的未填充矩阵不满足,必须退回逐元素的 `Copy_Atom<UniversalCopy<half_t>, half_t>`。

**取舍:** 谓词粒度由拷贝的向量宽度决定,向量越宽越快,但对尺寸整除性的要求越苛刻。

---

# 速查表

|问题|答案|
|---|---|
|`tensor(c)` 等于什么?|`data()[layout()(c)]`|
|视图 vs 拥有者的拷贝语义?|浅拷贝 vs 深拷贝,传参用引用|
|拥有型张量的 Layout 要求?|纯静态|
|`array_aligned` 默认对齐?|16 B;TMA 需显式 128 B|
|smem 超过 48 KiB 要做什么?|`cudaFuncSetAttribute(MaxDynamicSharedMemorySize)`,且与 launch 第 3 参数一致|
|smem 上限怎么定?|查 `Optin`,再减去 `sharedSizeBytes`,不要预设常数|
|`_` 切片做了什么?|偏移累加进指针,保留与 `_` 配对的模式|
|`group_modes<B,E>`?|把 `[B,E)` 模式打包成嵌套,不动指针|
|`dice` 与 `slice` 的区别?|`slice` 保留 `_`,`dice` 保留整数、剔除 `X`|
|一个 tiler 怎么服务 A/B/C?|4 参数 `local_tile` + `Step` 投影|
|越界怎么处理?|坐标张量跟随同样切分 + `elem_less` + `copy_if`|
|为什么不能写 `coord < shape`?|`tuple` 没有重载 `<`,必须用 `elem_less`|

**一句话总结:** Tensor 是"指针 + 布局",所有切分都只改布局;smem 容量要探测而非预设;一个 tiler 通过 `dice` 投影服务 A/B/C;边界靠"坐标张量与数据同步切分"生成谓词。

---

原笔记里的行号、文件路径和 CUTLASS 常量值我沿用原文,没有逐条对照源码。如果需要,我可以把它做成可编辑文档,或者接着把"数据路径与坐标路径并行切分"画成一张对照图。