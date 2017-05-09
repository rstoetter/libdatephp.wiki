Method WeeksInYear( )
-----
```
 public   mixed libdatephp\cDateISO::WeeksInYear()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

WeeksInYear() returns the number of weeks in the actual year

week numbers start with 1. The first week in the year has the number 1

Example:

$dt = new \libdatephp\cDate( 1, 1, 2017 );
assert( $dt-&gt;WeeksInYear( ) == 52 );






See also
----------


- [[cDateISO::SetDay()]]
- [[cDateISO::SetMonth()]]
- [[cDateISO::SetTimeStamp()]]
- [[cDateISO::SetWOY()]]
- [[cDateISO::SetYear()]]
- [[cDateISO::WeeksInYear()]]
