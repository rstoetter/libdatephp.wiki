Method eq( )
-----
```
 public   boolean libdatephp\cDate::eq(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

eq() aka &quot;equals&quot; returns true, if the date is the same as the date in the parameter

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;eq( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;



