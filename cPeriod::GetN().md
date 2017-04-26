Method GetN( )
-----
```
 public   \libdatephp\cDate libdatephp\cPeriod::GetN()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

GetN() returns the n-th day of the managed period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

echo $p1-&gt;GetN( 3 );






