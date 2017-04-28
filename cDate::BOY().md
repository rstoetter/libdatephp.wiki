Method BOY( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::BOY()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

BOY() aka &quot;bottom of year&quot; returns the cDate value of the day which is the first day ( January 1st ) of the year the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;BOY( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate the first day of the year of the managed date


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
