Method IsWeekday( )
-----
```
 public   boolean libdatephp\cDate::IsWeekday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsWeekday() returns true, if the date is a weekday

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsWeekday( ) ) do_someting( );





#### Returns
    boolean true, if the date is a weekday


See also
----------


- [[cDate::IsWeekday()]]
- [[cDate::IsWeekend()]]
