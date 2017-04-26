Method EOQ( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::EOQ()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

EOQ() aka &quot;bottom of quarter&quot; returns the cDate value of the day which is the last day of the quarter the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;EOQ( )-&gt;AsSQL( );




See also
----------


- [[cDate::BOM()]]
