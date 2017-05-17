Method AddDate( )
-----
```
 public   boolean libdatephp\cDateStrategyNoInterval::AddDate(\libdatephp\cDate $date_obj)
```
* Namespace : libdatephp
* Class name: [cDateStrategyNoInterval](libdatephp-cDateStrategyNoInterval)
* This method is defined by [libdatephp\cDateStrategyNoInterval](libdatephp-cDateStrategyNoInterval)

The method AddDate( ) adds a date $date_obj to the managed dates

If the starting date is not null and $date_obj is less than the starting date, than $date_obj will not be added.
If the ending date is not null and $date_obj is gretaer than the ending date, than $date_obj will not be added.



#### Arguments
* $date_obj **[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;is the date to add&lt;/p&gt;


#### Returns
    boolean true, if $date_obj was added


See also
----------


- [[cDateStrategyNoInterval::AddDate()]]
- [[cDateStrategyNoInterval::ContainsDate()]]
