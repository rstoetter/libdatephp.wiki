Method GetNextEventDate( )
-----
```
 public   \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method GetNextEventDate( ) returns a cDate, if





#### Arguments
* $obj_date_start **mixed** - &lt;p&gt;cDate The date, from which the calculation should start&lt;/p&gt;
* $is_first_date **mixed** - &lt;p&gt;bool true, if $obj_date_start is the first one out of a series. If it is true, and the starting date of the managed period of time is the same as $obj_date_start, the the starting date will be returned by the method. $is_first_date defaults to true&lt;/p&gt;


#### Returns
    \libdatephp\cDate|null returns a cDate, if a matching follower could be found or null, if not


See also
----------


- [[cDateStrategy::GetNextEventDate()]]
- [[cDateStrategy::IsEventDate()]]
