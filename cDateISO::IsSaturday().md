Method IsSaturday( )
-----
```
 public   boolean libdatephp\cDate::IsSaturday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsSaturday() returns true, if the date is a saturday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsSaturday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a saturday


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
