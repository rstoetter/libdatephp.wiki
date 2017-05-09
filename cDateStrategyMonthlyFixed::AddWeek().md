Method AddWeek( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::AddWeek(integer $n)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method AddWeek( $n ) adds the $n-th week of the month to the list of possible event weeks

The week numbers are one-based. The value 1 means the first week of a month and 5 the fith week. self::CONST_ANY_WEEK means the &#039;last week&#039;



#### Arguments
* $n **integer** - &lt;p&gt;the one-based week number to add to the list of possible weeks for events&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
