Method BOW( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::BOW()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

BOW() aka &quot;bottom of week&quot; returns the cDate value of the day which is the first day ( sunday ) of the week the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;BOW( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the first day of the week of the managed date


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
