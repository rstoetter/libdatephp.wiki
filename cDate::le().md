Method le( )
-----
```
 public   boolean libdatephp\cDate::le(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

le() aka &quot;lesser equal&quot; returns true, if the date is the same as $cmp or comes before $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;le( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;



