Method AddWeekDay( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::AddWeekDay(integer $n)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method AddWeekDay( $n ) adds the $n-th day of a week to the list of possible event days

The week day numbers are zero-based. The value 0 means the first day (sunday) in the week and 6 the last day (saturday).



#### Arguments
* $n **integer** - &lt;p&gt;the week day number to add to the list of possible event days&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
