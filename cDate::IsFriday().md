Method IsFriday( )
-----
```
 public   boolean libdatephp\cDate::IsFriday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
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


- [[cDate::IsSunday()]]
- [[cDate::IsMonday()]]
- [[cDate::IsTuesday()]]
- [[cDate::IsWednesday()]]
- [[cDate::IsThursday()]]
- [[cDate::IsFriday()]]
- [[cDate::IsSaturday()]]
- [[cDate::DOW()]]
