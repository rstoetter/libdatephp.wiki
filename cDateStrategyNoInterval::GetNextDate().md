Method GetNextDate( )
-----
```
 public   \libdatephp\cDate|null libdatephp\cDateStrategyNoInterval::GetNextDate(\libdatephp\cDate $date_start, boolean $date_is_first)
```
* Namespace : libdatephp
* Class name: [cDateStrategyNoInterval](libdatephp-cDateStrategyNoInterval)
* This method is defined by [libdatephp\cDateStrategyNoInterval](libdatephp-cDateStrategyNoInterval)

The method GetNextDate( ) returns the follower of $date_start or null.

The follower is the date, which comes chronically after $dt



#### Arguments
* $date_start **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;is the date, for which the follower should be searched&lt;/p&gt;
* $date_is_first **boolean** - &lt;p&gt;is true, when this is the first run&lt;/p&gt;
&lt;p&gt;the list is traversed item by item. If the date $date_start is less than the internal date compared to it, then the compared date is returned.&lt;/p&gt;


#### Returns
    \libdatephp\cDate|null the date, which follows after $date_start


See also
----------


- [[cDateStrategyNoInterval::AddDate()]]
- [[cDateStrategyNoInterval::ContainsDate()]]
- [[cDateStrategyNoInterval::GetFirstDate()]]
- [[cDateStrategyNoInterval::GetNextDate()]]
- [[cDateStrategyNoInterval::IsDate()]]
