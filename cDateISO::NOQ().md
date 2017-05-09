Method NOQ( )
-----
```
 public   integer libdatephp\cDate::NOQ()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

NOQ() returns the quarter of the year the date belongs to. Same as Quarter( )

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;NOQ( );





#### Returns
    integer the number of he quarter


See also
----------


- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::Quarter()]]
