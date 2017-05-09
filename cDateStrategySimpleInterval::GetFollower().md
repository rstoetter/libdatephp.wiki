Method GetFollower( )
-----
```
 public   \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method GetFollower( ) returns the next date AFTER $date, which fits to the specifications. $date itself will not be taken into consideration.





#### Arguments
* $date **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, which is the starting point for the next calculation&lt;/p&gt;
* $dt_next **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;GetFollower returns a cDate object, which is the starting point for the next calculation. ie If we are moving backwards and scheduling forward, then a correction is necessary&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the constant, which indicates the search direction. It defaults to DIRECTION_FORWARD&lt;/p&gt;


#### Returns
    \libdatephp\cDate cDate object with the next fitting date or null, if no fitting date could be found ( overflow, IsUnderflow)


See also
----------


- [[cDateStrategy::DIRECTION_BACKWARD]]
- [[cDateStrategy::DIRECTION_FORWARD]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetFollower()]]
