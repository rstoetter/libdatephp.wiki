Method Set( )
-----
```
 public   mixed libdatephp\cPeriod::Set()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Set() changes the values of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;Set( new cDate( 11, 23, 2017 ), new cDate( 11, 27, 2017 ) );






