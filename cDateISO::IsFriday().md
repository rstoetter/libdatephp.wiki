Method IsFriday( )
-----
```
 public   boolean libdatephp\cDate::IsFriday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsFriday() returns true, if the date is a friday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsFriday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a friday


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
