使用`feilong-core`的理由

1.  国内`中文注释`最完善的`中文`JAVA API
1.  有常用的工具类
1.	有常用的JAVA常量
1.	不必要的`Exception`转成了`RuntimeException`,可以减少不必要的代码
1.  有完善的单元测试


## "看一眼你就会爱上他"的方法 

### 1.ConvertUtil.toList(T...)

曾经,你调用每个api的时候,该api需要一个list参数, 但是你现在只有单对象

你需要这么写 

```JAVA

	List<Long> itemIds = new ArrayList<Long>();
	itemIds.add(itemId);
	
	sdkItemManager.findItemImageByItemIds(itemIds, null);
```

总感觉怪怪的, 很烦人


你现在可以这么写

```JAVA

	sdkItemManager.findItemImageByItemIds(ConvertUtil.toList(itemId), null);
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

	List<Long> skuIds=ConvertUtil.toList(9L, 10L, 13L, 18L, 20L);
	BundleValidateResult result = bundleManager.validateBundle(3L, skuIds, 10);

```


代码的可读性更高,更简洁

PS:如果使用 `import static` 代码会更简介



## 不能不说的异常处理

众所周知, JAVA 有 `checked exception` 和 `uncheckedException` 之分,也就是我们常说的 `RuntimeException`和 `Exception`
`checked exception`有其使用场景,但是我们日常开发过程中,并没有对他做特殊的代码处理 

比如,大部分小伙伴的代码是这样的 

```JAVA

	public ContactCommand toContactCommand(ContactCommand command) {
		try {
			BeanUtils.copyProperties(command, this);
		} catch (Exception e){
			LOGGER.error("", e);
			//or e.printStackTrace();
		}
		return command;
	}

```

其实细究下来,上述代码是不合理的, 如果转换的时候出现了异常,这里就会发生数据没有转换过去的情况,

这理论上是 RuntimeException,但是 `org.apache.commons.beanutils.BeanUtils` 里面使用的是`Exception`, 所以小伙伴不能不try... catch一下,但是 catch有可能仅仅写了log记录,有可能会出现逻辑问题(本来需要抛出异常让事务回滚)

这时可以使用  `com.feilong.core.bean.BeanUtil`

```JAVA

    public ContactCommand toContactCommand(ContactCommand command){
        com.feilong.core.bean.BeanUtil.copyProperties(command, this);
        return command;
    }
```

当然,如果你确定copy的对象相同属性名称的类型是一致的, 你可以使用 `PropertyUtil` ,可以有效的避免 不必要的类型转换,提高效率

代码简介,而且内部包装成的是 `RuntimeException`,如果需要特殊处理,你依然可以 `try...catch...`