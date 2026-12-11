# local_tile / local_partition 与坐标谓词

## 大纲

1. **inner / outer 两种划分**：谁拆谁，各自切出什么
2. **local_tile**：给线程块切 tile（inner partition）
3. **local_partition**：给线程切数据（outer partition）
4. **Proj（投影）**：只用线程布局或 tile 的部分维度
5. **坐标谓词**：identity tensor 加同样的切分，处理边界
6. **速查表**

---

## 1. 两种划分的本质

这两个函数都是上一轮 `zipped_divide` 的薄封装，区别只在于**取哪一个模式、保留哪一个模式**：

```
zipped_divide(A, T) = ((TileM,TileN), (RestM,RestN))
                         模式 0：tile 内      模式 1：tile 的编号
```

|用坐标选择|保留|得到的是|
|---|---|---|---|
|`local_tile`（inner）|模式 1（第几个 tile）|模式 0|一个**连续的块**|
|`local_partition`（outer）|模式 0（tile 内第几个位置）|模式 1|一个**跨步的子集**|

## 2. local_tile：给线程块切 tile

```cpp
local_tile(tensor, tiler, coord)
  = zipped_divide(tensor, tiler)( repeat<rank<0>>(_), coord )
```

`tiler` 是 tile 的**形状**（例如 `Shape<_128,_64>`），`coord` 选第几个 tile，结果是一个 `(TileM,TileN)` 的子 tensor。

**数值例子**：`A = (8,6):(1,8)`，`tiler = (4,3)`，`coord = (1,0)`

- `zipped_divide = ((4,3),(2,2)):((1,8),(4,24))`
- rest 坐标 `(1,0)` 的偏移是 `1*4 + 0*24 = 4`
- 结果是 `(4,3):(1,8)`，起点偏移 4，即第 4..7 行、第 0..2 列

**coord 里可以放 `_`**，表示该维度的 rest 模式整个保留：

```cpp
// gA: (BLK_M, BLK_K, k)，k 是沿 K 方向的 tile 个数
Tensor gA = local_tile(mA, Shape<_128,_64>{}, make_coord(blockIdx.x, _));
```

这是 GEMM 主循环最常见的写法。M 方向固定在本 block，K 方向留一个 `k` 模式，供主循环 `gA(_,_,k)` 逐块取用。

## 3. local_partition：给线程切数据

```cpp
local_partition(tensor, thr_layout, thr_idx)
  = zipped_divide(tensor, shape(thr_layout))( thr_coord, repeat<rank<1>>(_) )
  其中 thr_coord = thr_layout.get_flat_coord(thr_idx)
```

这里 `thr_layout` 当 tiler 用，意思是"把 tensor 按线程阵列的形状划分"。每个线程取**每个 tile 内自己对应的那一个位置**，所以结果是 `(RestM,RestN)`，也就是这个线程负责的所有值。

**数值例子**：`A = (4,4):(1,4)`，`thr_layout = (2,2):(1,2)`，线程 1

- `zipped_divide(A,(2,2)) = ((2,2),(2,2)):((1,4),(2,8))`
- 线程 1 的坐标是 `(1,0)`，起点偏移 1，剩下 `(2,2):(2,8)`
- 它拿到的偏移是 `1, 3, 9, 11`，即第 1、3 行 × 第 0、2 列

线程拿到的元素是**间隔排布**的，相邻线程拿相邻元素。这正是前面讲的 `raked_product` 那种"梳状"分布，也是访存合并所需要的形式。

**注意**：线程编号怎样对应线程坐标，由 `thr_layout` 的 stride 决定。`(16,8):(8,1)` 与 `(16,8):(1,16)` 即使 shape 相同，同一个 `threadIdx.x` 对应的坐标也不同。

## 4. Proj：只用部分维度

GEMM 里 A、B、C 共用同一个线程布局，但 A 只有 M、K 维，B 只有 N、K 维。这时用投影 `Step`，`_1` 表示该维度参与，`X` 表示不参与：

```cpp
local_tile(mA, tiler, coord, Step<_1, X, _1>{})
  = local_tile(mA, dice(Step, tiler), dice(Step, coord))

local_partition(sA, thr_layout, tid, Step<_1, X>{})
```

- `local_tile`：对 `(BLK_M, BLK_N, BLK_K)` 的 tiler 和 `(m, n, k)` 的 coord 做 `dice`，A 只留 M 与 K。
- `local_partition`：先用**完整**的线程布局把 `tid` 转成线程坐标 `(tm, tn)`，再按 Step 选出 `tm`。因此 A 的行划分使用线程的 M 坐标，所有 N 方向的线程共享同一份 A 数据。

这套写法让同一个线程布局可以同时给 A、B、C 做对齐的划分，不用为每个矩阵单独设计线程映射。

## 5. 坐标谓词：越界处理

### 问题

当 `M`、`K` 不是 tile 大小的整数倍时，边缘 tile 会越界。如果为每个线程手算"我的元素对应的全局坐标是多少"，既繁琐又容易出错。

### 思路：让坐标跟着数据一起被切分

`make_identity_tensor(shape)` 构造一个**值等于坐标本身**的 tensor：

```
cA(m, k) = (m, k)
```

它不占内存，是个纯布局（stride 用基向量表示）。因为它也是 tensor，所以可以用**和数据完全相同**的 `local_tile`、`local_partition` 来切分。数据 tensor 上被划到某个位置的元素，在坐标 tensor 上同一位置的值，就是它的全局坐标。

```cpp
Tensor cA = make_identity_tensor(make_shape(M, K));          // (M,K) -> (m,k)

Tensor cta_cA = local_tile(cA, Shape<_128,_64>{},
                           make_coord(blockIdx.x, _));       // (BLK_M,BLK_K,k)
Tensor thr_cA = local_partition(cta_cA(_,_,k), thr_layout, tid);

// 谓词：该线程的每个元素是否在界内
Tensor pred = make_tensor<bool>(shape(thr_cA));
for (int i = 0; i < size(pred); ++i)
    pred(i) = elem_less(thr_cA(i), shape(mA));               // 逐维比较 coord < shape

copy_if(pred, thr_gA, thr_sA);                               // 越界元素不拷贝
```

### 为什么这样做更好

- **一份切分逻辑**：数据和坐标走同一条切分链，不会出现两套索引公式对不上的 bug。
- **谓词与布局无关**：无论切分是 blocked、raked，还是多层嵌套，坐标自己跟着走。
- **按需生成**：谓词是寄存器里的一小组 bool，K 方向若不需要预测，可以只对边缘 tile 生成。

### 常见做法

只在**最后一个 K tile**或**边缘 M/N tile**上用谓词，其余 tile 走无谓词的快速路径。因为谓词的判定值只与 `coord` 和 `shape` 有关，所以可以把它们提前在 prologue 里算好，主循环复用。

## 6. 速查表

|函数|本质|第二个参数|第三个参数|结果|
|---|---|---|---|---|
|`local_tile`|`zipped_divide` 选**模式 1**|tile 形状|tile 编号 `coord`，可含 `_`|连续的 tile|
|`local_partition`|`zipped_divide` 选**模式 0**|线程布局|线程编号 `thr_idx`|该线程的间隔元素|
|`Step<...>` 投影|`dice` 掉不参与的维度|||一个线程布局适配 A/B/C|
|`make_identity_tensor`|值等于坐标的 tensor|全局 shape||配合相同的切分，得到每个元素的全局坐标|
|`elem_less(coord, shape)`|逐维比较|||越界谓词|

**一句话总结**：`local_tile` 把大矩阵切给线程块，`local_partition` 把块内数据分给线程，坐标 tensor 经过同样的切分，用来判断每个元素是否越界。

---

另外，上面 `local_partition` 的源码形式（`get_flat_coord`、`outer_partition` 的内部写法）是我凭记忆写的，实际版本可能略有出入，你对照一下 `include/cute/algorithm/tensor_algorithms.hpp` 与 `tensor_impl.hpp` 会更稳妥。数值例子我手算过。

需要的话，我可以接着用 `local_partition` 和 `Step` 把 sgemm 里 A、B、C 的划分完整走一遍。