Method WOM( )
-----
```
 public   integer libdatephp\cDate::WOM()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

WOM() returns the Nuber of the week in the month the date belongs to.

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;WOM( );





#### Returns
    integer the number of he week in the month


See also
----------


- [[cDate::Quarter()]]
- [[cDate::NOQ()]]
- [[cDate::NOW()]]
- [[cDate::WOY()]]
- [[cDate::WOM()]]
