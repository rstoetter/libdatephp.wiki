Method ForEachWeekday( )
-----
```
 public   mixed libdatephp\cPeriod::ForEachWeekday(string $func)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

ForEachDate() execute the function $func on each weekday in the managed period of time

Example:

use libdatephp;

function myfunc( $dt ) {
  echo &quot;\n&quot; . $dt-&gt;AsSQL( );
}

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$func = &quot;myfunc&quot;;
$p1-&gt;ForEachDate( $func );



#### Arguments
* $func **string** - &lt;p&gt;the function pointer&lt;/p&gt;



See also
----------


- [[cPeriod::ForEachDate()]]
