Method WeeksInQuarter( )
-----
```
 public   integer libdatephp\cDateISO::WeeksInQuarter()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

WeeksInQuarter() returns the number of weeks in the actual quarter the date belongs to.

Example:
```
$dt = new \libdatephp\cDate( 2, 22, 2017 );
echo &quot;\n weeks of quarter = &quot; . $dt-&gt;WeeksInQuarter( );
assert( $dt-&gt;WeeksInQuarter( ) == 13 );
$dt = new \libdatephp\cDate( 12, 22, 2017 );
echo &quot;\n weeks of quarter = &quot; . $dt-&gt;WeeksInQuarter( );
assert( $dt-&gt;WeeksInQuarter( ) == 14 );
```





#### Returns
    integer the week count of the actual quarter


See also
----------


- [[cDateISO::NOW()]]
- [[cDateISO::WOM()]]
- [[cDateISO::WOY()]]
- [[cDateISO::WeeksInQuarter()]]
- [[cDateISO::WeeksOfMonth()]]
- [[cDateISO::WeeksOfYear()]]
