# 题目说明
给你一个整数数组 `nums` ，找到其中最长严格递增子序列的长度。

子序列是由数组派生而来的序列，删除（或不删除）数组中的元素而不改变其余元素的顺序。例如，`[3,6,2,7]` 是数组 `[0,3,1,6,2,2,7]` 的子序列。

# 示例
![image](https://img-blog.csdnimg.cn/img_convert/5c76c570058fe3d67145c4d9f41f3cb8.png)

# 个人思路(动态规划)
## 抽象实现
1. `dp[i]` 表示包含 `num[i]` 情况下 `nums[0: i + 1]`最长子序列长度
2. 思考通过`dp[i-1]`推导出`dp[i]`的公式
```
for i in range(1, len_nums):
    for j in range(0, i):
        if nums[i] > nums[j]:
            dp_table[i] = max(dp_table[i], dp_table[j] + 1)
```
## 具体实现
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
# 个人思路（纸牌法）
## 解法说明
1. 遍历数组，取出每一个元素
2. 如果当前已经有元素堆：从左到右，如果元素堆上的最上层元素大于等于该元素，则将元素放在其上；如果所有元素堆均不满足要求，新建一元素堆，并将元素放在其上；如果当前不存在元素堆，则新建元素堆
3. 当遍历完数组之后，获得元素堆数即是最长递增子序列的长度。

## 代码实现
```
/**
 * 使用纸牌的方式 求最长递增子序列
 * @param data
 * @returns {number}
 */
function pokerLIS(data){
    let heap = new Array(data.length)
    let numLIS=0; // LIS的长度

    // 遍历数组
    data.forEach(function (value){
        for (let i=0; i<heap.length; i++){
            let array = heap[i];

            if (array == undefined){    // 如果元素堆为空或者遍历已有元素堆均不满足需求
                array = []
                array.push(value)
                heap[i] = array;
                numLIS ++;
                break
            } else if (array[array.length - 1] >= value ){     // 从左到右 第一个满足需求的元素堆
                array.push(value);
                break
            }
        }
    })

    return numLIS;
}
```
# 两种解法的对比与思考
- 对比第一种的动态规划和纸牌法，还是可以看出纸牌法 带来的巨大效率提升，即使理论上寻找合适元素堆需要O(N)的时间开销，二者应该都是O(N2)，但因为数据随机的情况下导致堆数增长远低于元素数目的增长，因此带来了速度的提升
![在这里插入图片描述](https://img-blog.csdnimg.cn/f03211a55f2041dfac9b8bfbac7bf2c8.png)

- 对数据已经排序的极端情况，第二种的纸牌方式由于查找的复杂度为O(N),所以效率急剧下降（下面的测试中 我们先对数据进行升序排列 再次计算）

![在这里插入图片描述](https://img-blog.csdnimg.cn/decf6ea4ee1a4f6380051f87427503bc.png)
 - 这时候我们引入 纸牌解法 的常见加速思路，即在找到符合第二步中大小判断的元素堆时，使用二分法的方式来进行加速；从而保证在查询的过程中为O(logN)的效率
![在这里插入图片描述](https://img-blog.csdnimg.cn/2e05a69ec8d544dbbefce75df8d4a915.png)
```
/**
 * 二分法的方式 求解最长递增子序列的长度
 * @param data
 * @returns {number}
 */
function binaryLIS(data){
    let heap = new Array(data.length)
    let heapNum = 0

    data.forEach(function (value){

        // 如果未能查询到合适的元素堆
        if (!binarySearch(0, heapNum)){
            let array = []
            array.push(value)
            heap[heapNum] = array
            heapNum ++;
        }

        // 二分法寻找合适的元素堆
        function binarySearch(start, end){

            let half;
            // 截至条件
            if (start >= end - 1){

                let array = heap[start]
                // 如果元素堆均为空
                if (array == undefined){
                    return false
                }

                if (array[array.length - 1] >= value){ // 如果该元素堆符合条件
                    array.push(value)
                    return true
                }else {
                    return false    // 如果该元素堆不符合条件
                }
            } else {
                half =  Math.floor((start + end) / 2);     // 寻找中间元素位置

                let array = heap[half]

                if (array[array.length - 1] < value){   // 如果该元素堆的最上层元素 小于新元素 搜索右侧
                    return binarySearch(half + 1, end)
                }else {
                    if (!binarySearch(start, half)){    // 搜索左侧且失败 则将新元素放在中间元素堆上 返回true
                        array.push(value);
                        heap[heapNum] = array
                        return true
                    }else {    // 搜素左侧成功 返回true
                        return true
                    }
                }

            }
        }
    })

    for (let i=0; i<heap.length; i++){
        let array = heap[i];

        if (array == undefined){
            return i;
        }
    }
}
```

# [LeetCode官方解答](https://leetcode-cn.com/problems/longest-increasing-subsequence/solution/zui-chang-shang-sheng-zi-xu-lie-by-leetcode-soluti/)
- 动态规划
- 贪心 + 二分查找