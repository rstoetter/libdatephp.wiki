Method GetFirstDate( )
-----
```
 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This is an **abstract** method
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The ABSTRACT method GetFirstDate( ) returns the first valid date of the series to be calculated according to the specifications
Subclasses have to code this method before the class can be used







#### Returns
    \libdatephp\cDate a cDate object with the first fitting date or null, if no fitting date could be found ( overflow, underflow)


See also
----------


- [[cDateStrategy::IsValid()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::FromString()]]
- [[cDateStrategy::GetPredecessor()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetArray()]]
