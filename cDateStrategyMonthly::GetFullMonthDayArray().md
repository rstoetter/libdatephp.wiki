Method GetFullMonthDayArray( )
-----
```
 public   mixed libdatephp\cDateStrategyMonthly::GetFullMonthDayArray(array $ary)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)
* This method is defined by [libdatephp\cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)

The method GetFullMonthDayArray( $ary ) returns in $ary 31 int entries. The entries are 1, when the specific
day is set and 0, when not

The array is zero-based - The array element with the index 0 stands for the first day in the month and 30
 for the 31-th day



#### Arguments
* $ary **array** - &lt;p&gt;the zero-based array with the days of a month&lt;/p&gt;



See also
----------


- [[cDateStrategyMonthly::AddMonthDay()]]
- [[cDateStrategyMonthly::ResetMonthDays()]]
- [[cDateStrategyMonthly::RemoveMonthDay()]]
- [[cDateStrategyMonthly::ExistsMonthDay()]]
- [[cDateStrategyMonthly::AddMonth()]]
- [[cDateStrategyMonthly::ResetMonths()]]
- [[cDateStrategyMonthly::RemoveMonth()]]
- [[cDateStrategyMonthly::ExistsMonth()]]
- [[cDateStrategyMonthly::GetFullMonthArray()]]
- [[cDateStrategyMonthly::GetFullMonthDayArray()]]
- [[cDateStrategyMonthly::GetMonthArray()]]
- [[cDateStrategyMonthly::GetMonthDayArray()]]
