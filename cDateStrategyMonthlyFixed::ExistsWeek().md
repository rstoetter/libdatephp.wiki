Method ExistsWeek( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::ExistsWeek(integer $n)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method ExistsWeek( $n ) returns true, if the week with the number $n is in the list of possible weeks for events

The week numbers are one-based. The value 1 means the first week of a month and 5 the fith week. the value of self::CONST_ANY_WEEK means the  &#039;last week&#039;



#### Arguments
* $n **integer** - &lt;p&gt;the number of the week to search in the list of possible weeks for events&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
