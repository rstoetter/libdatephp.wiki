Method IsTuesday( )
-----
```
 public   boolean libdatephp\cDate::IsTuesday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsTuesday() returns true, if the date is a tuesday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsTuesday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a tuesday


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
