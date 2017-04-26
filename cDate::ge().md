Method ge( )
-----
```
 public   boolean libdatephp\cDate::ge(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)

ge() aka &quot;greater equal&quot; returns true, if the date is the same as $cmp or comes after $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;ge( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;


#### Returns
    boolean returns true, if the managed date is the same as $cmp or comes after $cmp




