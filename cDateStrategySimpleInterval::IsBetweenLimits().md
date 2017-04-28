Method IsBetweenLimits( )
-----
```
 protected   boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method IsBetweenLimits( ) returns true, when the cDate $dt is greater or equal the starting date and $dt is less or equal the ending date





#### Arguments
* $dt **mixed** - &lt;p&gt;cDate the date, which should be checked, whether it is in the calculated period of time.&lt;/p&gt;


#### Returns
    boolean true, if an underflow or an overflow happemed


See also
----------


- [[cDateStrategy::IsUnderflow()]]
- [[cDateStrategy::IsOverflow()]]
- [[cDateStrategy::IsBetweenLimits()]]
- [[cDateStrategy::SetStartDate()]]
- [[cDateStrategy::GetStartDate()]]
- [[cDateStrategy::SetEndDate()]]
- [[cDateStrategy::GetEndDate()]]
