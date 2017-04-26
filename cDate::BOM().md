Method BOM( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::BOM()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

BOM() aka &quot;bottom of month&quot; returns the cDate value of the day which is the first day ( 1 st ) of the month the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;BOM( )-&gt;AsSQL( );




See also
----------


- [[cDate::BOM()]]
