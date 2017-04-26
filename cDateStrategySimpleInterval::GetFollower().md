Method GetFollower( )
-----
```
 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This is an **abstract** method

The ABSTRACT method GetFollower( ) returns the next date after $obj_date, which fits to the specifications
Subclasses have to code this method before the class can be used





#### Arguments
* $obj_date **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, which is the starting point for the next calculation&lt;/p&gt;
* $dt_next **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;the date the next call of GetFollower( ) should start with&lt;/p&gt;
* $direction **integer** - &lt;p&gt;the constant, which indicates the search direction. It defaults to DIRECTION_FORWARD&lt;/p&gt;


#### Returns
    \libdatephp\cDate cDate object with the next fitting date or null, if no fitting date could be found ( overflow, IsUnderflow)


See also
----------


- [[cDateStrategy::IsValid()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::FromString()]]
