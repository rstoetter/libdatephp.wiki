Method GetFullWeekArray( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthlyFixed::GetFullWeekArray(array $ary)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)
* This method is defined by [libdatephp\cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The method GetFullWeekArray( $ary ) returns in $ary 7 int entries. The entries are 1, when the specific
month is set and 0, when not

The array is zero-based - The array element with the index 0 stands for the first week and 4 for 5-th. The sixth element stands for the &quot;last week&quot;



#### Arguments
* $ary **array** - &lt;p&gt;the zero-based array with the weeks&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthlyFixed::AddWeek()]]
- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
- [[cDateStrategyMonthlyFixedParamsResetWeekdays()]]
