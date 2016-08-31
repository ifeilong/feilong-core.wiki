你可能不知道的 `Calendar` 之 `DAY_OF_WEEK`


## 1.背景:

百度知道上有人咨询了 `Calendar 设置 Calendar.DAY_OF_WEEK不正确的问题` 参见 http://zhidao.baidu.com/question/748936560786113052

他的入职时间是 `"2006-02-14"`,他想计算 `20年后的所在周的周六` ,问题问得很清晰

理论上是 `2026-02-14`所在周的周六,正好就是 `2026-02-14`

![](http://i.imgur.com/GxNW6Yw.png)

他写的代码是

```JAVA

public class Test {
	public static void main(String[] args) throws ParseException {
		SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd");
		Date date=sdf.parse("2006-02-14");
		System.out.println(sdf.format(date));

		Calendar c=Calendar.getInstance();
		c.setTime(date);
		c.add(Calendar.YEAR, 20);
		c.set(Calendar.DAY_OF_WEEK, Calendar.SATURDAY);

		System.out.println("入职20周年纪念日派对日期:"+sdf.format(c.getTime()));
	}
}

```

看上去没毛病,但是结果死活就是 `2026-02-21`


但是,在中间插入一行代码  `System.out.println(c.get(Calendar.DAY_OF_WEEK));`

```JAVA

public class Test {
	public static void main(String[] args) throws ParseException {
		SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd");
		Date date=sdf.parse("2006-02-14");
		System.out.println(sdf.format(date));

		Calendar c=Calendar.getInstance();
		c.setTime(date);
		c.add(Calendar.YEAR, 20);
		System.out.println(c.get(Calendar.DAY_OF_WEEK));//有就正确，没有就错误：输出2026-02-21

		c.set(Calendar.DAY_OF_WEEK, Calendar.SATURDAY);  //正确日期2026-02-14
		System.out.println("入职20周年纪念日派对日期:"+sdf.format(c.getTime()));
	}
}

```

结果就是正确的 `2026-02-14`

是不是很神奇?颠覆世界观,觉得不可思议?

 

## 6.参考

- http://bugs.java.com/view_bug.do?bug_id=4655637
- http://zhidao.baidu.com/question/748936560786113052