## 一、题目要点
- 只能买卖 **一次**；
- **先买后卖**（买入日 < 卖出日）；
- 赚不到钱就返回 `0`。

## 二、核心思想：一次遍历
| 变量          | 含义                        | 初始值            |
| ----------- | ------------------------- | -------------- |
| `minPrice`  | 走到今天为止，见过的**最低价格**（最佳买入价） | `int.MaxValue` |
| `maxProfit` | 到目前为止能拿到的**最大利润**         | `0`            |
每一天只做一件事：
![[assets/Pasted image 20261210194408.png|417]]
 为什么只用一次遍历就够？
 因为买入一定在卖出之前，遍历时 `minPrice` 永远是"过去"的最低价，天然满足"先买后卖"。  
这就是本题最重要的直觉：**利润 = 当前价 − 之前的最低价**，所以只需在遍历中不断更新"之前的最低价"。

## 三、图解例子
| 天   | 价格  | minPrice（此前最低） | 今天卖出利润 | maxProfit |
| --- | --- | -------------- | ------ | --------- |
| 1   | 7   | 7（更新）          | —      | 0         |
| 2   | 1   | 1（更新）          | —      | 0         |
| 3   | 5   | 1              | 4      | **4**     |
| 4   | 3   | 1              | 2      | 4         |
| 5   | 6   | 1              | 5      | **5**     |
| 6   | 4   | 1              | 3      | 5         |

## 四、C# 代码
```csharp
public class Solution
{
    public int MaxProfit(int[] prices)
    {
        // 记录走到当前位置之前的最低买入价
        // 初始设为 int.MaxValue，保证第一天价格一定会更新它
        int minPrice = int.MaxValue;

        // 记录能获得的最大利润
        // 初始为 0，若全程下跌则直接返回 0
        int maxProfit = 0;

        foreach (int price in prices)
        {
            if (price < minPrice)
            {
                // 今天更便宜 → 更新"历史最低价"（考虑今天买）
                minPrice = price;
            }
            else
            {
                // 今天不便宜 → 试着今天卖，用利润刷新最大值
                // price - minPrice 一定 >= 0
                maxProfit = Math.Max(maxProfit, price - minPrice);
            }
        }

        return maxProfit;
    }
}
```