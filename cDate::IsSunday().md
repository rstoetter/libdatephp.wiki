Method IsSunday( )
-----
```
 public   boolean libdatephp\cDate::IsSunday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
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


- [[cDate::IsSunday()]]
- [[cDate::IsMonday()]]
- [[cDate::IsTuesday()]]
- [[cDate::IsWednesday()]]
- [[cDate::IsThursday()]]
- [[cDate::IsFriday()]]
- [[cDate::IsSaturday()]]
- [[cDate::DOW()]]
