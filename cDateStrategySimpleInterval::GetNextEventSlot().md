Method GetNextEventSlot( )
-----
```
 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This is an **abstract** method
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method GetNextEventSlot(  ) returns the next date AFTER $obj_date, WITHOUT checking for special situations or
whether the date fits into the strategies&#039; boundaries.





#### Arguments
* $obj_date **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, which is the starting point for the next calculation&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the constant, which indicates the search direction. It defaults to DIRECTION_FORWARD&lt;/p&gt;


#### Returns
    \libdatephp\cDate cDate object with the next fitting date


See also
----------


- [[cDateStrategy::DIRECTION_BACKWARD]]
- [[cDateStrategy::DIRECTION_FORWARD]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetNextEventSlot()]]
