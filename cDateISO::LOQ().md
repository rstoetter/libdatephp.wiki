Method LOQ( )
-----
```
 public   integer libdatephp\cDate::LOQ()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

LOQ( ) aka &quot;Length of quarter&quot; returns the number of days in the quarter the managed date is in

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;LOQ( );





#### Returns
    integer the number of days in the quarter of the managed date


See also
----------


- [[cDate::LOM()]]
- [[cDate::LOW()]]
- [[cDate::LOY()]]
