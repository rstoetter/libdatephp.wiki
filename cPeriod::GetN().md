Method GetN( )
-----
```
 public   \libdatephp\cDate libdatephp\cPeriod::GetN(integer $n)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

GetN() returns the n-th day of the managed period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

echo $p1-&gt;GetN( 3 );



#### Arguments
* $n **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the zero based index of the wanted day&lt;/p&gt;



