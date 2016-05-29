[Validator](/src/main/java/com/feilong/core/Validator.java)  判断对象是否为null或者Empty


## 示例:

当你需要判断字符串是否是null或者empty的时候, 比如

```JAVA

	if (path == null || "".equals(path.trim())){
		//do some logic
	
	}
```

可以使用  

```JAVA

	if (Validator.isNullOrEmpty(path)){
		//do some logic
	
	}

```

替代,可以有效的避免由于手误带来的不必要的错误,并且代码可读性更高,对于字符串的判断 方法等同于 `org.apache.commons.lang3.StringUtils.isBlank(CharSequence)`


## 支持判断类型

Validator除了可以判断字符串之外,还支持判断以下类型:


Type | 判断依据 
:---- | :---------
null==Object  | 直接返回true
`Collection`  | 使用其 `Collection#isEmpty()`
`Map`  | 使用其 `Map#isEmpty()`
`String`  |  使用 `String#trim().length()<=0`效率高;
`Enumeration`  | 使用 `Enumeration#hasMoreElements()`
`Iterator`  | 使用 `Iterator#hasNext()`
`Object[]`  | 判断length==0;注:二维数组不管是primitive 还是包装类型,都instanceof Object[];
`byte[]`| 判断length==0
`char[]`| 判断length==0
`int[]`| 判断length==0
`short[]`| 判断length==0
`float[]`| 判断length==0
`double[]`| 判断length==0

该类同时还提供  `Validator.isNotNullOrEmpty(Object)`方法,判断对象是否不为Null或者Empty