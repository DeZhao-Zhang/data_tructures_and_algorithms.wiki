Welcome to the data_tructures_and_algorithms wiki!

# 排序

| 排序方式 | 时间复杂度 | 空间复杂度 | 稳定 | 思想
| :-----| ----: | :----: |----: | :----: |
| 归并排序 | o(nlogn) | o(nlogn) |YES| 分治(递归) |
| 快速排序 | o(nlogn) | o(1) |YES| 分治(递归) |

## 归并排序

![image](https://github.com/DeZhao-Zhang/data_tructures_and_algorithms/assets/21255807/e207d64a-b6df-4b5a-be83-58043c3b7e7d)

```
// 归并排序算法, A是数组，n表示数组大小
merge_sort(A, n) {
  merge_sort_c(A, 0, n-1)
}

// 递归调用函数
merge_sort_c(A, p, r) {
  // 递归终止条件
  if p >= r  then return

  // 取p到r之间的中间位置q
  q = (p+r) / 2
  // 分治递归
  merge_sort_c(A, p, q)
  merge_sort_c(A, q+1, r)
  // 将A[p...q]和A[q+1...r]合并为A[p...r]
  merge(A[p...r], A[p...q], A[q+1...r])
}
```
## 快速排序
![image](https://github.com/DeZhao-Zhang/data_tructures_and_algorithms/assets/21255807/db14e933-8e20-41a7-86cc-67c4f87a0229)

```
// 快速排序，A是数组，n表示数组的大小
quick_sort(A, n) {
  quick_sort_c(A, 0, n-1)
}
// 快速排序递归函数，p,r为下标
quick_sort_c(A, p, r) {
  if p >= r then return
  
  q = partition(A, p, r) // 获取分区点
  quick_sort_c(A, p, q-1)
  quick_sort_c(A, q+1, r)
}

partition(A, p, r) {
  pivot := A[r]
  i := p
  for j := p to r-1 do {
    if A[j] < pivot {
      swap A[i] with A[j]
      i := i+1
    }
  }
  swap A[i] with A[r]
  return i

```

# 数据结构与算法
## LRU(Least Recently Used)
### 思路
1. `cache`必须有序，如此才可以快速的区分数据的使用新旧
2. 需要在`cache`中快速的找到某个`key`是否存在并得到对应的`val`
3. 每次访问`cache`中的某个`key`,需要将其变为最新的，所以`cache`需要支持在任意位置快速插入和移除元素

总结：为了满足2 可以使用`map`来进行构建，为了满足 1、3 可以使用双向链表来构建


## LFU(Least Frequently Used)
### 思路
1. 需要在`cache`中快速的找到某个`key`是否存在并得到对应的`val`(`keyToVal`), 更新其访问次数(`keyToFreq`)，更新频率对应的key链表(`freqToKeyLinked`的`remove` 和 `add`函数)
2. 如果`cache`已满，需要在下一次`put`时找到访问频率最小的`key`列表中最旧的元素(`freqToKeyLinked`的`remove`函数),留一个`minFreq`作为标记

