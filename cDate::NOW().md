Method NOW( )
-----
```
 public   integer libdatephp\cDate::NOW()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

NOW() returns the Nuber of the week in the year the date belongs to. Same as WOY()

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;NOW( );





#### Returns
    integer the number of he week


See also
----------


- [[cDate::Quarter()]]
- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::WOY()]]
- [[cDate::WOM()]]
