# feilong-core Package介绍:

Package | Description 
:---- | :---------
com.feilong.core  | 常用工具类, [TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java),[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)
com.feilong.core.`bean`  | 封装了`commons-beanutils`,最大的特点是使用了`BeanUtilException`(RuntimeException),常见的类有[BeanUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/BeanUtil.java),[PropertyUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/PropertyUtil.java),[ConvertUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/bean/ConvertUtil.java)
com.feilong.core.`date`  | 提供了常用的日期操作,常见的类有[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java),[CalendarUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/CalendarUtil.java),[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)
com.feilong.core.`lang`  | 提供了`java.lang`包下常用的类的操作
com.feilong.core.`lang.reflect`  | 提供了常用的`java.lang.reflect`包下类的操作,以及封装了 `org.apache.commons.lang3.reflect`包
com.feilong.core.`net`  | 提供了`java.net`包下常用的类的操作
com.feilong.core.`text`  | 提供了`java.text`包下常用的类的操作
com.feilong.core.`util`  | 提供了`java.util`包下常用的类的操作 ,比如[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java),[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java),[PropertiesUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/PropertiesUtil.java),...etc.
com.feilong.core.`util.comparator`  | 提供了常用的`Comparator`,最常用的是[PropertyComparator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/comparator/PropertyComparator.java)
com.feilong.`tools.jsonlib`  | 封装了`json-lib-2.4-jdk15`包,提供JSON类型的常见操作,`对象和json的相互转换`,`json数据的format`等等,参见 [JsonUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/tools/jsonlib/JsonUtil.java)
com.feilong.`tools.slf4j`  | 调用了`slf4j-api`包下类,来进行字符串的格式化输出,参见 [Slf4jUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/tools/slf4j/Slf4jUtil.java)


# 类和方法介绍: 

## com.feilong.core包,常见工具类,包含以下class

Class | Description 
:---- | :---------
[Validator](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/Validator.java)  | 判断对象是否为null或者Empty
[DatePattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/DatePattern.java)  | 定义了常见的时间Pattern
[TimeInterval](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/TimeInterval.java)  | 定义了常见的时间间隔

## date包,时间日期操作核心类,提供了常见的日期操作,包含以下3个class

Class | Description 
:---- | :---------
[DateUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateUtil.java)  | 封装了常见的Date操作
[CalendarUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/CalendarUtil.java)  | 封装了常见的Calendar操作
[DateExtensionUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/date/DateExtensionUtil.java)  | 日期扩展工具类,重在个性化输出结果,针对业务个性化显示


## util包,提供了常见的日期操作,包含以下7个class

Class | Description 
:---- | :---------
[CollectionsUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/CollectionsUtil.java)  | Collection 工具类
[MapUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/MapUtil.java)  |  Map工具类
[PropertiesUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/PropertiesUtil.java)  | 操作properties配置文件
[RegexUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RegexUtil.java)  | 正则表达式工具类
[RegexPattern](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/RegexPattern.java)  | 正则表达式格式,内置常用正则表达式
[RandomUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/RandomUtil.java)  | 随机数工具类.
[ResourceBundleUtil](https://github.com/venusdrogon/feilong-core/tree/master/src/main/java/com/feilong/core/util/ResourceBundleUtil.java)  | ResourceBundle 工具类