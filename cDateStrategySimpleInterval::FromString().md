Method FromString( )
-----
```
 public  abstract   mixed libdatephp\cDateStrategy::FromString(string $str)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This is an **abstract** method
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The ABSTRACT method FromString( ) reads its specifications from the string $str
Subclasses have to code this method before the class can be used.

The string template can be used for serialization.

The calendars for celebrities and holidays remain untouched.



#### Arguments
* $str **string** - &lt;p&gt;the specifications as string&lt;/p&gt;



See also
----------


- [[cDateStrategy::FromString()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::IsValid()]]
