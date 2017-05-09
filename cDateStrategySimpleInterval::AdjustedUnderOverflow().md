Method AdjustedUnderOverflow( )
-----
```
 public   mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method AdjustedUnderOverflow( ) adjusts the cDate $date_test, when it is not inside the boundaries of
the specifications of the actual strategy.

If no adjustment is possible ( overflow and DIRECTION_FORWARD or underflow and DIRECTION_BACKWARD ), then $date_test is set to null



#### Arguments
* $date_test **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;the date, which should be adjusted&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the actual direction; defaults to DIRECTION_FORWARD&lt;/p&gt;



See also
----------


- [[cDateStrategy::FromString()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::IsValid()]]
