Method AddWeeks( )
-----
```
 public   mixed libdatephp\cPeriod::AddWeeks()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

AddWeeks() adds $i weeks to the boundaries. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;AddWeeks( 4 );






