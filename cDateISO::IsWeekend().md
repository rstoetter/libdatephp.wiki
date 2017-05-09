Method IsWeekend( )
-----
```
 public   boolean libdatephp\cDate::IsWeekend()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsWeekend() returns true, if the date is a weekend

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsWeekend( ) ) do_someting( );





#### Returns
    boolean true, if the date is weekend


See also
----------


- [[cDate::IsWeekday()]]
- [[cDate::IsWeekend()]]
