使用feilong-core的理由

1.  国内中文注释最完善的中文JAVA API
2.  国内最易用的JAVA API
3.  有常用的工具类
4.	有常用的JAVA常量
5.	一些Exception转成了RuntimeException,可以减少非必要的代码


## "看一眼你就会爱上他"的方法 

### ConvertUtil.toList(T...)

曾经,你调用每个api的时候,该api需要一个list参数, 但是你现在只有单对象

你需要这么写 

```JAVA

	List<Long> itemIds = new ArrayList<Long>();
	itemIds.add(itemId);
	
	sdkItemManager.findItemImageByItemIds(itemIds, null)
```

总感觉怪怪的, 很烦人


你现在可以这么写

```JAVA

	sdkItemManager.findItemImageByItemIds(ConvertUtil.toList(itemId), null)
```


一行代码,轻松快乐的写代码


同样 下面的代码 

```JAVA

		List<Long> skuIds = new ArrayList<Long>();
		skuIds.add(9L);
		skuIds.add(10L);
		skuIds.add(13L);
		skuIds.add(18L);
		skuIds.add(20L);
		BundleValidateResult result = bundleManager.validateBundle(3L, skuIds, 10);

```

依然,可以简写 


```JAVA

	BundleValidateResult result = bundleManager.validateBundle(3L, ConvertUtil.toList(9L, 10L, 13L, 18L, 20L), 10);

```


代码的可读性更高,更简洁





