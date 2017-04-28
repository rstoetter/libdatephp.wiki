Method GetNextEventSlot( )
-----
```
 public   \libdatephp\cDate libdatephp\cDateStrategyMonthly::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)
* This method is defined by [libdatephp\cDateStrategyMonthly](libdatephp-cDateStrategyMonthly)

The method GetNextEventSlot(  ) returns the next date after $obj_date, WITHOUT checking for special situations or
whether the date fits into the strategies&#039; boundaries.





#### Arguments
* $obj_date **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, which is the starting point for the next calculation&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the constant, which indicates the search direction. It defaults to DIRECTION_FORWARD&lt;/p&gt;


#### Returns
    \libdatephp\cDate cDate object with the next fitting date


See also
----------


- [[cDateStrategyMonthly::GetFollower()]]
- [[cDateStrategyMonthly::GetFirstDate()]]
- [[cDateStrategyMonthly::DIRECTION_BACKWARD]]
- [[cDateStrategyMonthly::DIRECTION_FORWARD]]
