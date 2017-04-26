Method gt( )
-----
```
 public   boolean libdatephp\cDate::gt(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

gt() aka &quot;greater than&quot; returns true, if the date is after $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;gt( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;



