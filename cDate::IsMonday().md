Method IsMonday( )
-----
```
 public   boolean libdatephp\cDate::IsMonday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsMonday() returns true, if the date is a monday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsMonday( ) ) do_someting( ) ;





#### Returns
    boolean true, if the date is a monday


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
