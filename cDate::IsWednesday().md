Method IsWednesday( )
-----
```
 public   boolean libdatephp\cDate::IsWednesday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsWednesday() returns true, if the date is a wednesday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsWednesday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a wednesday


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
