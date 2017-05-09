Method ExistsWeekDay( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::ExistsWeekDay(integer $n)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method ExistsWeekDay( $n ) returns true, if the week day number $n is in the list of possible event days

The week day numbers are zero-based. The value 0 means the first day in the week ( sunday ) and self::CONST_ANY_WEEK the last day ( saturday).



#### Arguments
* $n **integer** - &lt;p&gt;the week day number to search in the list of possible event days&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
