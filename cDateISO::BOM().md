Method BOM( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::BOM()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

BOM() aka &quot;bottom of month&quot; returns the cDate value of the day which is the first day ( 1 st ) of the month the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;BOM( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the first day of the month of the managed date


See also
----------


- [[cDate::BOM()]]
- [[cDate::BOQ()]]
- [[cDate::BOW()]]
- [[cDate::BOY()]]
- [[cDate::EOM()]]
- [[cDate::EOQ()]]
- [[cDate::EOW()]]
- [[cDate::EOY()]]
