Method FirstWeekday( )
-----
```
 private   mixed libdatephp\cDateStrategyMonthlyFixed::FirstWeekday(integer $w, integer $month, integer $year, integer $wd, integer $direction, \libdatephp\cDateISO $dt_start)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method FirstWeekday(  ) tries to find the first day of week, which comes after / before ( depending on $direction ) $dt_start.





#### Arguments
* $w **integer** - &lt;p&gt;the week of month, which can be changed&lt;/p&gt;
* $month **integer** - &lt;p&gt;the month, which can be changed&lt;/p&gt;
* $year **integer** - &lt;p&gt;the year, which can be changed&lt;/p&gt;
* $wd **integer** - &lt;p&gt;the day of week, which can be changed&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the direction - DIRECTION_FORWARD or DIRECTION_BACKWARD&lt;/p&gt;
* $dt_start **[libdatephp\cDateISO](libdatephp-cDateISO)** - &lt;p&gt;dt_start is the date, where to start&lt;/p&gt;





