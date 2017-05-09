Method GetFullWeekDayArray( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::GetFullWeekDayArray(array $ary)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method GetFullWeekDayArray( $ary ) returns in $ary 6 int entries. The entries are 1, when the specific
week day is set and 0, when not

The array is zero-based - The array element with the index 0 stands for the first week day 6 for the last one



#### Arguments
* $ary **array** - &lt;p&gt;the zero-based array with the week days&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
