# 几种 divide

## 1. logical_divide

```
logical_divide(A, B) = composition(A, make_layout(B, complement(B, size(A))))
```

这是 divide 的基础定义，用到了前面讲的 complement 和 composition：

1. `complement(B, size(A))` 给出 B 的重复空间，也就是"tile 有多少份、每份跳多远"。
2. `make_layout(B, complement)` 得到 `(tile, rest)`，这是一个 **A 的坐标重排器**。
3. 用 `composition` 把 A 按这个重排器重新读一遍。

结果是 `(tile, rest)`：模式 0 是一个 tile 内的元素，模式 1 是 tile 的编号。

**1D 例子**

- `A = 16:1`，`B = 4:1`：`complement(4:1, 16) = 4:4`，结果 `(4,4):(1,4)`，即连续分块。
- `A = 16:1`，`B = 4:2`：`complement(4:2, 16) = (2,2):(1,8)`，结果 `(4,(2,2)):(2,(1,8))`。tile 取的是 `{0,2,4,6}`，rest 枚举偏移 `0,1,8,9`。

**当 B 是 tiler（tuple）时，按模式分别 divide**，这是 2D 里最常见的用法：

```
A    = (8,6):(1,8)           // 8x6 列主序
Tile = Shape<_4,_3>          // 每个 tile 4x3

logical_divide(A, Tile) = ((4,2),(3,2)) : ((1,4),(8,24))
```

- 行模式：`8:1 ÷ 4:1 = (4,2):(1,4)`
- 列模式：`6:8 ÷ 3:1 = (3,2):(8,24)`

结果保持 **rank 不变**，每个维度各自拆成 `(tile_i, rest_i)`。

## 2. zipped_divide

把 logical_divide 的结果 zip，所有 tile 模式聚到一起，所有 rest 模式聚到一起：

```
((TileM,TileN),(RestM,RestN))
```

```
zipped_divide(A, Tile) = ((4,3),(2,2)) : ((1,8),(4,24))
```

结果是 **rank-2：模式 0 = 整个 tile，模式 1 = tile 的坐标**。取出第 `(m,n)` 个 tile 只需：

```cpp
zipped_divide(A, Tile)(_, make_coord(m, n))   // 得到一个 4x3 的 tile
```

CuTe 的 `local_tile(tensor, tile, coord)` 本质就是这个。

## 3. tiled_divide

tile 模式聚在一起，rest 模式**展开**：

```
((TileM,TileN), RestM, RestN)
```

```
tiled_divide(A, Tile) = ((4,3),2,2) : ((1,8),4,24)
```

rank 是 `1 + R`，rest 各维度单独保留。适合在 kernel 里直接用 `(_, m, n)` 切片，各个 grid 维度对应各个 rest 模式。

## 4. flat_divide

全部展平，没有任何嵌套：

```
(TileM, TileN, RestM, RestN)
```

```
flat_divide(A, Tile) = (4,3,2,2) : (1,8,4,24)
```

适合需要对 tile 内、tile 外各个维度逐个索引的场景，例如 `flat_divide(...)(_, _, m, n)`。

## 对比总结

|结果结构|取第 (m,n) 个 tile|
|---|---|---|
|`logical_divide`|`((TileM,RestM),(TileN,RestN))`|`((_,m),(_,n))`|
|`zipped_divide`|`((TileM,TileN),(RestM,RestN))`|`(_, (m,n))`|
|`tiled_divide`|`((TileM,TileN),RestM,RestN)`|`(_, m, n)`|
|`flat_divide`|`(TileM,TileN,RestM,RestN)`|`(_, _, m, n)`|

四者**元素和偏移完全一致**，只是模式的嵌套方式不同，选哪个取决于你想怎么写切片。

## 与 product 的关系

- `divide` 是把一个大布局**拆**成 `(tile, rest)`。
- `product` 是把 `(block, tiles)` **拼**成大布局。

它们的 zip 变体也有对应关系：`zipped_divide` 对应 `zipped_product`，`tiled_divide` 对应 `tiled_product`，`flat_divide` 对应 `flat_product`。

## 一个补充说明

上一轮讲 `blocked_product` 和 `raked_product` 时，我用 `zip(get<0>(lp), get<1>(lp))` 做了简化推导。实际上 CuTe 对 2D 的 block 和 tiler 是**按模式分别做 logical_product**，再 zip 起来。最终的结果形式（`((2,3),(2,4))` 与 `((3,2),(4,2))`）和直观含义不变，但如果你读源码，会看到它是按模式展开的。

接下来可以讲 `local_partition` / `local_tile`，它们就是基于这些 divide 写的线程与线程块划分。