Method BOQ( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::BOQ()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

BOQ() aka &quot;bottom of quarter&quot; returns the cDate value of the day which is the first day of the quarter the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;BOQ( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the first day of the quarter of the managed date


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
