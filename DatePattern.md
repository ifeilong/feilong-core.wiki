[DatePattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/DatePattern.java) 内置常用的时间pattern

当需要将时间转成指定格式的字符串的时候,

原先你可能写作:

```JAVA

	DateUtil.date2String(new Date(), "yyyy-MM-dd HH:mm:ss")
	
```

现在你可以写作:

```JAVA

	DateUtil.date2String(new Date(), DatePattern.COMMON_DATE_AND_TIME)

```

**优点**

1.  代码可读性更高
2.  可以有效的避免由于手误带来的不必要的错误