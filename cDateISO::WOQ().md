Method WOQ( )
-----
```
 public   integer libdatephp\cDate::WOQ()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

WOQ( ) returns the one-based number of the week in the quarter the date belongs to.

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
assert( $dt-&gt;WOQ( ) == 1 );
echo &quot;\n woq = &quot; . $dt-&gt;WOQ();
$dt-&gt;GoWOM( 5 );
assert( $dt-&gt;WOQ( ) == 5 );
$dt-&gt;SetDate( 4, 28, 2017 );
echo &quot;\n woq = &quot; . $dt-&gt;WOQ();
assert( $dt-&gt;WOQ( ) == 5 );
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
