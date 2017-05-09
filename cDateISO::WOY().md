Method WOY( )
-----
```
 public   integer libdatephp\cDate::WOY()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

WOY() returns the ISO number of the week in the year the date belongs to. Same as NOW()

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;WOY( );





#### Returns
    integer the number of he week


See also
----------


- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::Quarter()]]
- [[cDate::WOM()]]
- [[cDate::WOY()]]
