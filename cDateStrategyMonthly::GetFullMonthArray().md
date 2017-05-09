Method GetFullMonthArray( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthly::GetFullMonthArray(array $ary)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)
* This method is defined by [libdatephp\cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)

The method GetFullMonthArray( $ary ) returns in $ary 12 int entries. The entries are 1, when the specific
month is set and 0, when not

The array is zero-based - The array element with the index 0 stands for the january and 11 for december



#### Arguments
* $ary **array** - &lt;p&gt;the zero-based array with the months&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthly::AddMonth()]]
- [[cDateStrategyMonthly::AddMonthDay()]]
- [[cDateStrategyMonthly::ExistsMonth()]]
- [[cDateStrategyMonthly::ExistsMonthDay()]]
- [[cDateStrategyMonthly::GetFullMonthArray()]]
- [[cDateStrategyMonthly::GetFullMonthDayArray()]]
- [[cDateStrategyMonthly::GetMonthArray()]]
- [[cDateStrategyMonthly::GetMonthDayArray()]]
- [[cDateStrategyMonthly::RemoveMonth()]]
- [[cDateStrategyMonthly::RemoveMonthDay()]]
- [[cDateStrategyMonthly::ResetMonthDays()]]
- [[cDateStrategyMonthly::ResetMonths()]]
