Method Skip( )
-----
```
 public   mixed libdatephp\cPeriod::Skip()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Skip() moves the boundaries for $i days. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;Skip( -14 );






