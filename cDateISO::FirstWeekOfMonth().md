Method FirstWeekOfMonth( )
-----
```
 public   \libdatephp\cDateISO libdatephp\cDateISO::FirstWeekOfMonth(integer $month, integer $year)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

FirstWeekOfMonth( ) returns the date to the first monday of a month.

If $month and $year are null, then the actual month will be taken

The first week does not start on the 1-st of the month but on the first monday.

without $month and $year:
The month the date belongs to according to ISO will be taken as month.
ie: If the third January is the date and the month begins according to ISO with the firth January, Then
if $strict is false, then the January will be taken as month and the first monday of January will be
returned. But if $strict is true, then the first monday of December will be returned.

```
$dt = new \libdatephp\cDate( 4, 1, 2017 );
for ( $i = 0; $i &lt; 5; $i++ ) {
  $dt = new \libdatephp\cDate( 5, 18, 2017 );
  $dt-&gt;GoWOM( $i + 1 );
  echo &quot;\n The week &quot; . ( $i + 1 ) . &quot; starts with &quot; . $dt-&gt;AsSQL( ) . &#039;. The month has &#039; . $dt-&gt;WeeksOfMonth( ) . &#039; weeks&#039;;
}
```



#### Arguments
* $month **integer** - &lt;p&gt;the month to use. Defaults to null. If $month and $year are null, then the actual month and year will be taken&lt;/p&gt;
* $year **integer** - &lt;p&gt;the year to use. Defaults to null. If $month and $year are null, then the actual month and year will be taken&lt;/p&gt;


#### Returns
    \libdatephp\cDateISO the date of the first week of the month


See also
----------


- [[cDateISO::FirstWeekOfMonth()]]
- [[cDateISO::LastWeekOfMonth()]]
