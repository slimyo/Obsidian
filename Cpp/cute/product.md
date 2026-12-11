# 几种 product 与 tile_to_shape

它们都建立在前面讲的 `logical_product` 之上，区别只在于结果的**模式如何重新组织**。

## 1. logical_product

```
logical_product(block, tiler) = (block, composition(complement(block, size(block)*cosize(tiler)), tiler))
```

结果始终是 **二元嵌套 `(block, tiles)`**：模式 0 是整个 block，模式 1 是"tile 在重复空间里的排布"。它不关心 block 和 tiler 各自有几个模式，所以 block 的 R 个模式仍然挤在第 0 个模式里。

**2D 例子**，下面三个 product 共用：

```
block = (2,2):(2,1)        // 2x2 行主序，size 4，cosize 4
tiler = (3,4):(4,1)        // 3x4 个 tile，行主序，cosize 12
```

- `complement(block, 4*12=48) = 12:4`
- `composition(12:4, (3,4):(4,1)) = (3,4):(16,4)`（逐模式：`3:(4*4)`，`4:(1*4)`）

```
logical_product = ((2,2),(3,4)) : ((2,1),(16,4))
```

## 2. blocked_product

```
blocked_product(block, tiler)
  = coalesce( zip(get<0>(lp), get<1>(lp)), Step<1,1,...>{} )
```

`zip` 把 `((b0,b1),(t0,t1))` 重排成 `((b0,t0),(b1,t1))`，也就是**按维度配对**。结果的每个模式对应原来的一个维度（行、列），模式内部是 `(block_i, tile_i)`，**block 在内、变化最快**。

```
blocked_product = ((2,3),(2,4)) : ((2,16),(1,4))
```

- 行坐标 = `r_block + 2 * r_tile`
- 列坐标 = `c_block + 2 * c_tile`

即每个 block 占据一块**连续的矩形区域**，tile 把这些矩形拼成大矩阵。

## 3. raked_product

```
raked_product(block, tiler)
  = coalesce( zip(get<1>(lp), get<0>(lp)), Step<1,1,...>{} )
```

和 blocked 的区别只是 zip 时两个参数**对调**：模式内部变成 `(tile_i, block_i)`，**tile 在内、变化最快**。

```
raked_product = ((3,2),(4,2)) : ((16,2),(4,1))
```

- 行坐标 = `r_tile + 3 * r_block`
- 相邻坐标属于**不同的 tile**，同一个 block 的元素被"梳开"散布在整个矩阵上（像耙子 rake 的齿）。

**两者的直观区别**：把 block 想成"一个线程负责的数据"。

- blocked：线程拿到一块**连续**区域。
- raked：线程拿到**跨步散布**的元素，相邻线程访问相邻地址，更利于合并访存（coalescing）。

## 4. tile_to_shape

```
tile_to_shape(block, trg_shape, ord_shape = GenColMajor)
  product_shape = trg_shape / shape(block)         // 逐模式整除
  return coalesce( blocked_product(block, make_ordered_layout(product_shape, ord_shape)), ... )
```

它是 `blocked_product` 的**便捷封装**：你不用自己写 tiler 布局，只给出目标形状 `trg_shape`，它会：

1. 算出需要重复多少份：`product_shape = trg_shape / shape(block)`，要求**整除**。
2. 用 `ord_shape` 生成这些 tile 的排列顺序（`GenColMajor` 默认、`GenRowMajor`，或 `Step<_2,_1>` 这类自定义维度优先级）。
3. 调 `blocked_product`，结果形状与 `trg_shape` 同构（congruent）。

**例子**：`block = (2,2):(2,1)`，`tile_to_shape(block, (6,8))`

`product_shape = (3,4)`。

- `GenRowMajor`：tile 排布为 `(3,4):(4,1)`，结果 `((2,3),(2,4)):((2,16),(1,4))`，与上面 blocked 的例子相同。
- `GenColMajor`：tile 排布为 `(3,4):(1,3)`，此时 `composition(12:4, (3,4):(1,3)) = (3,4):(4,12)`，结果 `((2,3),(2,4)):((2,4),(1,12))`。

两者的 **block 内部布局不变**，不同的只是 tile 之间在内存里怎么排。

典型用途是共享内存：先定义一个小的 swizzle atom，再 `tile_to_shape(atom, Shape<_128,_64>{})` 铺满整个 smem tile。

## 对比总结


|结果结构|每个模式内部|备注|
|---|---|---|---|
|`logical_product`|`(block, tiles)`||不配对，最原始|
|`blocked_product`|`((b0,t0),(b1,t1),…)`|block 内、tile 外|连续块平铺|
|`raked_product`|`((t0,b0),(t1,b1),…)`|tile 内、block 外|交错/梳状平铺|
|`tile_to_shape`|与 `trg_shape` 同构|同 blocked|自动算 tiler，可指定 tile 顺序|


另外还有 `zipped_product`（`((b0,b1),(t0,t1))` 的 zip 形式，不 coalesce）和 `tiled_product`（`((b0,b1),t0,t1)`，tile 模式展开），原理相同，只是模式重排方式不同。

需要的话，我可以接着用 `blocked_product` / `raked_product` 构造一个 TV layout（线程-值布局），这是它们在 MMA/Copy 里最常见的用法。