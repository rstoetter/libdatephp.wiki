Method Weekday( )
-----
```
 public   integer libdatephp\cDate::Weekday()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

Weekday() returns the weekday of the date Is the same eas DOW( )

The zero-based representation of the weekday will be returned (DOW_SUNDAY = 0 .. DOW_SATURDAY = 6).

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;Weekday( );





#### Returns
    integer the weekday


See also
----------


- [[cDate::DOW()]]
- [[cDate::Weekday()]]
