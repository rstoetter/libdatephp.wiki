Method IsSunday( )
-----
```
 public   boolean libdatephp\cDate::IsSunday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsSunday() returns true, if the date is a sunday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsSunday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a sunday


See also
----------


- [[cDate::DOW()]]
- [[cDate::IsFriday()]]
- [[cDate::IsMonday()]]
- [[cDate::IsSaturday()]]
- [[cDate::IsSunday()]]
- [[cDate::IsThursday()]]
- [[cDate::IsTuesday()]]
- [[cDate::IsWednesday()]]
