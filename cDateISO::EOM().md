Method EOM( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::EOM()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

EOM() aka &quot;end of month&quot; returns the cDate value of the day which is the last day of the month the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;EOM( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the last day of the month of the managed date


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
