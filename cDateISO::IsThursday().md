Method IsThursday( )
-----
```
 public   boolean libdatephp\cDate::IsThursday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsThursday() returns true, if the date is a thursday

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
assert( $dt-&gt;WOM( ) == 1 );
echo &quot;\n wom = &quot; . $dt-&gt;WOM();
$dt-&gt;GoWOM( 5 );
assert( $dt-&gt;WOM( ) == 5 );
$dt = new \libdatephp\cDate( 1, 1, 2017 );
$dt-&gt;GoWOM( 5, \libdatephp\cDate::DOW_THURSDAY );
assert( $dt-&gt;IsThursday( ) );
assert( $dt-&gt;eq( new \libdatephp\cDate( 2,2,2017) ) );
```





#### Returns
    boolean true, if the date is a thursday


See also
----------


- [[cDate::DOW()]]
- [[cDate::IsFriday()]]
- [[cDate::IsMonday()]]
- [[cDate::IsSaturday()]]
- [[cDate::IsSunday()]]
- [[cDate::IsThursday()]]
- [[cDate::IsTuesday()]]
- [[cDate::IsWednesday()]]
