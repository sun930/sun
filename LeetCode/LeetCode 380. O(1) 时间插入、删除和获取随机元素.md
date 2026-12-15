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
