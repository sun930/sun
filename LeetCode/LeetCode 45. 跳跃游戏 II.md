## 一、题目要点
- 数组 `nums`，`nums[i]` 表示从 `i` 处**最多**往前跳多少步；
- 从下标 `0` 出发，要跳到 **最后一个下标 `n-1`**；
- 问：**最少要跳几次**？
- **题目保证一定能到**（不用处理"到不了"的情况）。

## 二、核心思想：BFS 逐层扩展（一圈一圈扩地盘）
### 直觉铺垫
一次跳跃能落到**多个**位置，这些位置的跳跃次数**相同**。所以：
- 不需要关心"具体站在哪一格"；
- 只需关心 **"当前这一层能到的最右边界"** 和 **"下一层能到的最右边界"**。
### 层次视角
![[assets/Pasted image 20261210204707.png]]
### 两个变量的含义
|变量|含义|作用|
|---|---|---|
|`currentEnd`|**当前层**能到达的最右位置|走到它 → 当前层"走完" → 该扩层|
|`farthest`|**下一层**能到达的最右位置|每走一格都更新，用于扩层时切换|
## 三、图解：手动走一遍

`nums = [2, 3, 1, 1, 4]`，终点下标 `4`。

初始：`jumps =0`，`currentEnd = 0`，`farthest = 0`

|i|nums[i]|farthest = max(farthest, i+nums[i])|i == currentEnd？|jumps|currentEnd|
|---|---|---|---|---|---|
|0|2|max(0, 2) = 2|✅|**1**|**2**|
|1|3|max(2, 4) = 4|❌|1|2|
|2|1|max(4, 3) = 4|✅|**2**|**4**|

## 四、代码
```csharp
public class Solution
{
    public int Jump(int[] nums)
    {
        int jumps = 0;        // 已扩展的层数 = 跳跃次数
        int currentEnd = 0;   // 当前层的右边界
        int farthest = 0;     // 下一层的右边界

        // 只遍历到 n-2，不处理终点自身，避免多算一次跳跃
        for (int i = 0; i < nums.Length - 1; i++)
        {
            // 从当前位置侦察下一层最远能到哪
            farthest = Math.Max(farthest, i + nums[i]);

            // 当前层走完 → 必须扩层
            if (i == currentEnd)
            {
                jumps++;
                currentEnd = farthest;

                // 已覆盖终点，提前结束
                if (currentEnd >= nums.Length - 1)
                {
                    break;
                }
            }
        }

        return jumps;
    }
}
```