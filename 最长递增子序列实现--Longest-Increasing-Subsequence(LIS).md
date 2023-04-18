# 最长递增子序列

## 题目说明
给你一个整数数组 `nums` ，找到其中最长严格递增子序列的长度。

子序列是由数组派生而来的序列，删除（或不删除）数组中的元素而不改变其余元素的顺序。例如，`[3,6,2,7]` 是数组 `[0,3,1,6,2,2,7]` 的子序列。

## 示例
![image](https://user-images.githubusercontent.com/21255807/115872483-715cc980-a474-11eb-88e2-b34e97779448.png)

## 个人思路(动态规划)
### 抽象实现
1. `dp[i]` 表示包含 `num[i]` 情况下 `nums[0: i + 1]`最长子序列长度
2. 思考通过`dp[i-1]`推导出`dp[i]`的公式
```
for i in range(1, len_nums):
    for j in range(0, i):
        if nums[i] > nums[j]:
            dp_table[i] = max(dp_table[i], dp_table[j] + 1)
```
### 具体实现
```
/**
 * 求一个数组的最长递增子序列的长度
 * @param data
 * @returns {number}
 */
function longestIncreasingSubsequence(data){
    let dp = new Array(data.length).fill(1)
    for (let i=1; i<data.length;i++){
        for (let j=0;j<i;j++){
            if (data[j] < data[i]){
                dp[i] = Math.max(dp[j]+1, dp[i])
            }
        }
    }

    let max_length = 0
    dp.forEach(function (value){
        max_length = Math.max(value, max_length);
    })

    return max_length
}
```
## [LeetCode官方解答](https://leetcode-cn.com/problems/longest-increasing-subsequence/solution/zui-chang-shang-sheng-zi-xu-lie-by-leetcode-soluti/)
- 动态规划
- 贪心 + 二分查找
