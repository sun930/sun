- 字典（Dictionary）：可以快速判断一个数有没有、增删 O (1)，但是**不能随机抽一个数**。想随机拿要遍历，很慢。
- 动态列表 List：可以按下标随机拿（`list[下标]`，刚好满足 `getRandom`）。但是如果你删掉中间某个位置，后面元素全部往前挪 → O (n)，超时。

 所以搭配使用：

1. `List<int> _nums`：存放所有真实数字，用来随机取值
2. `Dictionary<int, int> _map`：存【值 → 它在 List 里面的下标】，用来快速找位置

## Insert 插入

逻辑：

- 如果字典已经有这个值 → 返回 false，不能重复插
- 没有：加到 List 的尾巴；然后在字典记下：这个值，下标等于 List 的最后位置
- 返回 true
```csharp

public bool Insert(int val)
{
    if (_valToIndex.ContainsKey(val))
        return false;

    _valToIndex[val] = _nums.Count;
    _nums.Add(val);
    return true;
}

```
## GetRandom 随机取

随机生成一个合法下标，直接从 List 拿。List 按下标访问是 O (1)。
```csharp
public int GetRandom() 
{ 
	int randomIndex = _rand.Next(_nums.Count); 
	return _nums[randomIndex]; 
}
```
## Remove 删除
如果直接删 List 中间元素，代价很高。 **技巧：把要删的元素和列表最后一个元素交换，然后直接删掉列表末尾！删末尾是 O (1)**

一步一步走： 假设现在 `_nums = [5, 1, 3]`，map：`5→0，1→1，3→2` 现在要删掉 `val = 1`

1. 拿到要删的值的下标：`idx = 1`
2. 拿到列表最后一个值：`lastVal = 3`
3. 把列表下标 1 的位置覆盖成 3：`_nums[1] = 3`
4. 更新字典：3 现在跑到下标 1 了，`_valToIndex[3] = 1`
5. 删掉 List 最后一个元素
6. 在字典删掉 `val=1` 的记录
```csharp

public bool Remove(int val)
{
    if (!_valToIndex.ContainsKey(val))
        return false;

    int idx = _valToIndex[val];
    int lastVal = _nums[_nums.Count - 1];

    // 末尾元素挪到被删除位置，更新它的下标记录
    _nums[idx] = lastVal;
    _valToIndex[lastVal] = idx;

    // 砍掉尾巴 + 删除字典记录
    _nums.RemoveAt(_nums.Count - 1);
    _valToIndex.Remove(val);

    return true;
}


```