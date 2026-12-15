给定 `int[] citations`，每个元素代表一篇论文引用次数。 **h 指数定义：求最大的 h，使得数组里面至少有 h 个元素 ≥ h。**

关键点：

1. h 有双重身份：既是满足条件的**元素个数**，又是元素数值的**门槛**
2. h 的取值范围：`0 ≤ h ≤ citations.Length`，h 不可能超过论文总篇数
3. ❌误区：不是找数组最大数字，不是求和、求平均
示例：`[100,2,1]`，数组长度 n=3

- h=3：统计≥3 的数字只有 1 个，1≥3 不成立
- h=2：统计≥2 的数字有 2 个 (100,2)，2≥2 成立 →答案 h=2
## 思路推导

暴力思路（逻辑正确，但慢 O (n²)） h 从最大可能值 n 往下逐一尝试： 统计数组中 ≥ h 的元素数量，如果数量 ≥ h，直接返回当前 h。

优化：排序加速 O (n log n)

1. 将数组**降序排序**，把大的数字放前面。
2. 取前 k 个数字（k=1,2,3…），前 k 个就是数组中最大的 k 个数字。
3. 前 k 个里面**最后那一个（下标 i = k‑1）就是这 k 个的最小值**。
    - 如果这个最小值 ≥ k：代表至少 k 个元素≥k，更新 h=k
    - 如果最小值 ＜ k：后面数字只会更小，直接 break，不用继续循环
## 代码
```csharp
public class Solution
{
    public int HIndex(int[] citations)
    {
        Array.Sort(citations);
        Array.Reverse(citations);

        int h = 0;
        for (int i = 0; i < citations.Length; i++)
        {
            int k = i + 1;
            if (citations[i] >= k)
            {
                h = k;
            }
            else
            {
                break;
            }
        }
        return h;
    }
}
```