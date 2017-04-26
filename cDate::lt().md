Method lt( )
-----
```
 public   boolean libdatephp\cDate::lt()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

lt() aka &quot;less than&quot; returns true, if the date is before the date $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;lt( cDate( ) ) ) do_someting( );






