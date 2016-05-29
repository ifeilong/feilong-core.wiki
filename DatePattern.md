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


## 内置pattern

以下是内置pattern:


常量 											| 值
:---- 										| :---------
`COMMON_DATE`  								| `yyyy-MM-dd`
`CHINESE_COMMON_DATE`  						| `yyyy年MM月dd日`
`COMMON_TIME`  								| `HH:mm:ss`
`COMMON_TIME_WITHOUT_SECOND`  					| `HH:mm`
`COMMON_DATE_AND_TIME`  						| `yyyy-MM-dd HH:mm:ss`
`CHINESE_COMMON_DATE_AND_TIME`  				| `yyyy年MM月dd日 HH:mm:ss`
`COMMON_DATE_AND_TIME_WITH_MILLISECOND`			| `yyyy-MM-dd HH:mm:ss.SSS`
`COMMON_DATE_AND_TIME_WITHOUT_SECOND`  			| `yyyy-MM-dd HH:mm`
`COMMON_DATE_AND_TIME_WITHOUT_YEAR_AND_SECOND`  	| `MM-dd HH:mm`
`TIMESTAMP`  									| `yyyyMMddHHmmss`
`TIMESTAMP_WITH_MILLISECOND`  					| `yyyyMMddHHmmssSSS`
`YEAR_AND_MONTH`  							| `yyyy-MM`
`MONTH_AND_DAY`  								| `MM-dd`
`MONTH_AND_DAY_WITH_WEEK`  					| `MM-dd(E)`
`ddMMyyyyHHmmss`  							| `dd/MM/yyyy HH:mm:ss`
`yy`  										| `yy`
`yyyy`  										| `yyyy`
`MM`  										| `MM`
`yyyyMMdd`  									| `yyyyMMdd`
`mmss`  										| `mmss`
`HH`  										| `HH`
`TO_STRING_STYLE`  							| `EEE MMM dd HH:mm:ss zzz yyyy`
