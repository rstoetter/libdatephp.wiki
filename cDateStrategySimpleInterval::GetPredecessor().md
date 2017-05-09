Method GetPredecessor( )
-----
```
 public   \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method GetPredecessor( ) returns the previous date before $obj_date, which fits to the specifications





#### Arguments
* $obj_date **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, where the calculation shoudl start&lt;/p&gt;
* $dt_prev **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;a cDate object, which should be the starting point for the next calculation&lt;/p&gt;


#### Returns
    \libdatephp\cDate cDate object with the next fitting date or null, if no fitting date could be found ( overflow, underflow)


See also
----------


- [[cDateStrategy::GetArray()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetPredecessor()]]
