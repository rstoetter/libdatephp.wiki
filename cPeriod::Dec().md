Method Dec( )
-----
```
 public   mixed libdatephp\cPeriod::Dec()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Dec() decreases the boundaries for 1 day. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;Dec( );






