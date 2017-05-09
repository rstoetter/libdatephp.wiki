Method NOW( )
-----
```
 public   integer libdatephp\cDate::NOW()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

NOW() returns the ISO number of the week in the year the date belongs to. Same as WOY()

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;NOW( );





#### Returns
    integer the number of he week in the year


See also
----------


- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::Quarter()]]
- [[cDate::WOM()]]
- [[cDate::WOY()]]
