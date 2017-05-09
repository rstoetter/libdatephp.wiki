Method EOW( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::EOW()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

EOW() aka &quot;end of week&quot; returns the cDate value of the day which is the last day ( saturday ) of the week the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;EOW( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the last day of the week of the managed date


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
