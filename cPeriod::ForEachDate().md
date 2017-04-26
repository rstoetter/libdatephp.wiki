Method ForEachDate( )
-----
```
 public   mixed libdatephp\cPeriod::ForEachDate()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

ForEachDate() execute the function $func on each date in the managed period of time

Example:

use libdatephp;

function myfunc( $dt ) {
  echo &quot;\n&quot; . $dt-&gt;AsSQL( );
}

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$func = &quot;myfunc&quot;;
$p1-&gt;ForEachDate( $func );




See also
----------


- [[cPeriod::ForEachWeekday()]]
