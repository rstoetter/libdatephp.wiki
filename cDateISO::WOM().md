Method WOM( )
-----
```
 public   integer libdatephp\cDate::WOM()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

WOM() returns the one-based number of the week in the month the date belongs to.

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
assert( $dt-&gt;WOM( ) == 1 );
echo &quot;\n wom = &quot; . $dt-&gt;WOM();
$dt-&gt;GoWOM( 5 );
assert( $dt-&gt;WOM( ) == 5 );
```





#### Returns
    integer the number of he week in the month


See also
----------


- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::Quarter()]]
- [[cDate::WOM()]]
- [[cDate::WOQ()]]
- [[cDate::WOY()]]
