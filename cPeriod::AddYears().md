Method AddYears( )
-----
```
 public   mixed libdatephp\cPeriod::AddYears()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

AddYears() adds $i years to the boundaries. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;AddYears( 3 );






