Method SetFirst( )
-----
```
 public   mixed libdatephp\cPeriod::SetFirst()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

SetFirst() sets the starting date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;SetFirst( new cDate( 11, 23, 2017 ) );






