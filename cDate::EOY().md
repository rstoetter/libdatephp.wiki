Method EOY( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::EOY()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

EOY() aka &quot;end of year&quot; returns the cDate value of the day which is the last day ( December 31th ) of the year the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;EOY( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the last day of the year of the managed date


See also
----------


- [[cDate::BOW()]]
- [[cDate::EOW()]]
- [[cDate::BOM()]]
- [[cDate::EOM()]]
- [[cDate::BOQ()]]
- [[cDate::EOQ()]]
- [[cDate::BOY()]]
- [[cDate::EOY()]]
