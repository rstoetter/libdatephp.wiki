Method RemoveWeekDay( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::RemoveWeekDay(integer $n)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method RemoveWeekDay( $n ) removes the $n-th day of a week from the list of possible event days

The week day numbers are zero-based. The value 0 means the first day (sunday) in the week and self::CONST_ANY_WEEK the last day (saturday).



#### Arguments
* $n **integer** - &lt;p&gt;the week day number to remove from the list of possible event days&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
