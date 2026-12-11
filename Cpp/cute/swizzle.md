
# 1. Swizzle<B, M, S> 的位域含义

源码 `include/cute/swizzle.hpp:43-79`：

```
0bxxxxxxxxxxxxxxxYYYxxxxxxxZZZxxxx
                              ^--^  M：最低 M 位不动
                 ^-^       ^-^      B：YYY、ZZZ 各自的位宽
                   ^---------^      S：YYY 相对 ZZZ 的移位距离
```

|参数|含义|约束|
|---|---|---|
|`M` (MBase)|最低 M 位保持不变，即 2^M 个连续元素不被打乱||
|`B` (BBits)|参与异或的两个位段的位宽，共 2^B 种置换||
|`S` (SShift)|YYY 掩码相对 ZZZ 掩码的移位距离|`abs(S) >= B`|

当 S > 0 时（源码 66-78 行）：

```
bit_msk = (1 << B) - 1
zzz_msk = bit_msk << M          // 目标区：第 [M, M+B) 位
yyy_msk = bit_msk << (M + S)    // 源区：  第 [M+S, M+S+B) 位
apply(offset) = offset ^ ((offset & yyy_msk) >> S)
```

要点：

- 源区起点是 **M+S**，不是 S。
- `abs(S) >= B` 保证 YYY 与 ZZZ 不重叠。
- `apply` 只修改 ZZZ，YYY 保持原样，所以再调用一次就还原：`f(f(x)) = x`，是对合双射。

# 2. 单位问题：`<3,3,3>` 与 `<3,4,3>` 是同一种 swizzle

**Swizzle 作用在它所复合的 Layout 的输出偏移单位上**，单位不同，M、S 的取值就不同。

**half_t 元素偏移**（`sgemm_sm80.cu:358`），单位 2 B：

- 128-bit 向量 = 16 B = 8 个 half_t = 2³，所以 **M = 3**。
- 一行 128 B = 64 个 half_t = 2⁶。要对 8 个 16B 向量组做全排列，需要 **B = 3**。
- 行索引从第 6 位开始，6 = M + S，所以 **S = 3**。
- 结果为 `Swizzle<3,3,3>`。

**字节偏移**（TMA 描述符）：CuTe 内部把布局按字节 `downcast<2>` 成 `uint8_t` 偏移：

- 16 B = 2⁴，所以 **M = 4**，B、S 不变。
- 结果为 `Swizzle<3,4,3>`，对应 `copy_traits_sm90_tma_swizzle.hpp:50-52,81-84` 中的 `M == 4, B == 3 => SmemSwizzleBits::B128`。

物理内存上两者是**完全同一种 128B swizzle**。

# 3. ComposedLayout 的类型特征

`composition(Swizzle<3,3,3>{}, base_layout)`（`swizzle_layout.hpp:321-325`）返回：

```
ComposedLayout<Swizzle<3,3,3>, Int<0>, BaseLayout>   // layout_composed.hpp:54
```

|行为|说明|位置|
|---|---|---|
|求值|`swizzle(offset + layout_b(coord))`|`layout_composed.hpp:118`|
|`shape/size/cosize/rank`|全部透传给 `layout_b()`|`:232-277`|
|`stride(composed)`|**被显式 `= delete`**，没有线性步长，对 swizzled smem 布局调 `stride(sA)` 会编译报错|`:102,241`|
|`max_common_vector`|自动封顶为 `Int<(1<<M)>`，向 TiledCopy 保证最多按 2^M = 8 个 half_t（128-bit）向量化|`swizzle_layout.hpp:513`|

# 4. Bank 号公式的推导

假设 smem 基地址至少 128 B 对齐，元素类型为 half_t。

**第 1 步：元素偏移 → 字节地址**

```
byte_addr = offset × 2
```

**第 2 步：字节地址 → 4 字节字下标**（32 个 bank，每个宽 4 B）

```
word_idx = floor(byte_addr / 4) = floor(offset × 2 / 4)
```

相邻两个 half_t（偏移 2k 与 2k+1）落在同一个 4 B 字内。

**第 3 步：字下标 → bank 编号**

```
bank_id = word_idx mod 32 = (offset * 2 / 4) % 32
```

C++ 中 `*` 与 `/` 左结合，先乘后整除，所以可以直接这样写。二进制视角下等价于取 offset 的第 [1, 5] 位：

```
bank_id = (offset >> 1) & 31
```

# 5. 128-bit 向量事务与冲突判定

`ldmatrix` 或 `cp.async.cg`（16 B）每个线程一次访问连续 8 个 half_t（`offset+0 .. offset+7`），恰好覆盖 **4 个连续 bank**：

```
BankGroup(base) = { ((base + 2w) * 2 / 4) % 32 | w = 0,1,2,3 }
```

一个 128 B 的 smem wavefront 由 **8 个线程 × 每线程 4 个 bank = 32 次 bank 访问**组成：

- 32 次访问恰好各覆盖 0..31 一次：**1-way，零冲突**。
- 有 K 个线程落入同一组 4-bank：**K-way 冲突**。

# 6. 为什么必须同时检验两种访问模式

GEMM 主循环里，同一块 8×64（half_t）smem tile 会被**写**和**读**两种不同的 wavefront 访问，结论不能混用。

**模式 A：S2R `ldmatrix.m8n8.x4.b16`**  
8 个线程（r = 0..7）同时读**同一列块 `c_vec`** 在 **8 个不同行**上的 16 B 向量。

**模式 B：G2S `cp.async` 128-bit**  
`sgemm_sm80.cu:368-370` 中 `ThrLayout = (16,8):(8,1)`，`ValLayout = (1,8)`。**同一行 r** 上 8 个连续线程（`c_vec = 0..7`）组成一个 wavefront，写入该行全部 64 个 half_t。

**三种候选布局的实测**（[本地 Host 验证]，`ch02_algebra_and_smem_swizzle.cu:128-175`）：

记 `(row, k_tile = col/8, k_in = col%8)`。

|候选 8×64 布局|偏移位结构|模式 A（读）|模式 B（写）|
|---|---|---|---|
|① 未 swizzle 行主序 `(_8,_64):(_64,_1)`|`(row<<6) \| (k_tile<<3) \| k_in`，bits [3,6) 只含 k_tile|**8-way**：跨行步长 128 B，8 行撞同一组 4-bank|1-way|
|② 未 swizzle 分块 `(_8,(_8,_8)):(_8,(_1,_64))`|`(k_tile<<6) \| (row<<3) \| k_in`，bits [3,6) 只含 row|1-way：8 行天然错开 16 B = 4 bank|**8-way**：同行跨 k_tile 步长 128 B，全撞同一组|
|③ `Swizzle<3,3,3>` ∘ ② 的基布局|`(k_tile<<6) \| ((row ^ k_tile)<<3) \| k_in`，bits [3,6) 为 `row ^ k_tile`|1-way|1-way|

**③ 为什么两侧同时成立：**

- 模式 A 固定 `k_tile`，遍历 `row = 0..7`，则 `row ^ k_tile` 遍历 0..7 各一次。
- 模式 B 固定 `row`，遍历 `k_tile = 0..7`，则 `row ^ k_tile` 同样遍历 0..7 各一次。
- bits [3,6) 决定 16 B 向量落在 128 B 行内的哪一组 4-bank，遍历 0..7 就恰好铺满 32 个 bank。

**教训：** 布局 ② 若只测 ldmatrix 会被判为"无冲突"，实际是把 8-way 冲突转嫁给了 G2S 写。检查 bank conflict 必须读写两种模式都测。

---

# 速查表

|问题|答案|
|---|---|
|Swizzle 改哪几位？|用 [M+S, M+S+B) 位异或到 [M, M+B) 位|
|为什么是对合？|YYY 不被修改，再做一次异或抵消|
|half_t 的 128B swizzle？|`Swizzle<3,3,3>`|
|字节单位的 128B swizzle？|`Swizzle<3,4,3>`，即 TMA 的 `B128`|
|`stride(composed_layout)`？|编译错误，已 `delete`|
|half_t 偏移的 bank 号？|`(offset * 2 / 4) % 32 = (offset >> 1) & 31`|
|一个 16 B 向量占几个 bank？|4 个连续 bank|
|一个 wavefront 几个线程？|8 个（8 × 4 = 32 bank）|
|验证 smem 布局要测什么？|模式 A（S2R 同列块）和模式 B（G2S 同行）**都要测**|

原笔记里有几处 LaTeX 渲染乱码（`'_' allowed only in math mode`），我已全部改成纯文本和代码块。文中的行号与实测结论沿用原笔记，我没有逐条对照源码重新核验。

如果需要，我可以把它做成可编辑的文档，也可以接着推导 ③ 的 bank 映射表，逐行列出 8×8 的 bank 分配。