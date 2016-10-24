# feilong-core Package介绍:

Package | Description 
:---- | :---------
com.feilong.core  | 常用工具类, [TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java),[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)
com.feilong.core.`bean`  | 封装了`commons-beanutils`,最大的特点是使用了`BeanUtilException`(RuntimeException),常见的类有[BeanUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/BeanUtil.java),[PropertyUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/PropertyUtil.java),[ConvertUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/ConvertUtil.java)
com.feilong.core.`date`  | 提供了常用的日期操作,常见的类有[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java),[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)
com.feilong.core.`lang`  | 提供了`java.lang`包下常用的类的操作
com.feilong.core.`lang.reflect`  | 提供了常用的`java.lang.reflect`包下类的操作,以及封装了 `org.apache.commons.lang3.reflect`包
com.feilong.core.`net`  | 提供了`java.net`包下常用的类的操作
com.feilong.core.`text`  | 提供了`java.text`包下常用的类的操作
com.feilong.core.`util`  | 提供了`java.util`包下常用的类的操作 ,比如[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java),[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java),...etc.
com.feilong.core.`util.comparator`  | 提供了常用的`Comparator`,最常用的是[PropertyComparator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/comparator/PropertyComparator.java)
com.feilong.`tools.jsonlib`  | 封装了`json-lib-2.4-jdk15`包,提供JSON类型的常见操作,`对象和json的相互转换`,`json数据的format`等等,参见 [JsonUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/tools/jsonlib/JsonUtil.java)
com.feilong.`tools.slf4j`  | 调用了`slf4j-api`包下类,来进行字符串的格式化输出,参见 [Slf4jUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/tools/slf4j/Slf4jUtil.java)


# 类和方法介绍: 

## com.feilong.core包,常见工具类,包含以下`9`个class

Class | Description 
:---- | :---------
[Alphabet](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Alphabet.java)  | 常用字母表
[CharsetType](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/CharsetType.java)  | 常用字符编码
[DatePattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/DatePattern.java)  | 常用的日期模式
[NumberPattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/NumberPattern.java)  | 常用的数字模式
[RegexPattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/RegexPattern.java)  | 常用的正则表达式模式
[TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java)  | 常用时间间隔
[URIComponents](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/URIComponents.java)  | uri中使用的字符常量
[UncheckedIOException](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/UncheckedIOException.java)  | IO runtime exception
[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)  | 判断对象是否为null或者Empty

## com.feilong.core.date包,时间日期操作核心类,提供了常见的日期操作,包含以下`2`个class

Class | Description 
:---- | :---------
[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java)  | 封装了常见的Date操作
[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)  | 日期扩展工具类,重在个性化输出结果,针对业务个性化显示


## com.feilong.core.util包,提供了常见的日期操作,包含以下`8`个class

Class | Description 
:---- | :---------
[AggregateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/AggregateUtil.java)  | 专门用来统计数据的工具类
[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java)  | Collection 工具类
[EnumerationUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/EnumerationUtil.java)  | Enumeration工具类
[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java)  |  Map工具类
[RandomUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RandomUtil.java)  | 随机数工具类.
[RegexUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RegexUtil.java)  | 正则表达式工具类
[ResourceBundleUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/ResourceBundleUtil.java)  | ResourceBundle 工具类
[SortUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/SortUtil.java)  | 专注于排序的工具类,对数组,list以及map有很好的支持
