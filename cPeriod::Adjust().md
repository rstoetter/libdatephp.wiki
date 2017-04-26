Method Adjust( )
-----
```
 public   mixed libdatephp\cPeriod::Adjust()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Adjust() sets the boundaries of $p

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

echo $p1-&gt;Adjust( $p2 );






