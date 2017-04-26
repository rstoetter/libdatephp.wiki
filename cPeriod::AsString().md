Method AsString( )
-----
```
 public   string libdatephp\cPeriod::AsString()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

AsString() returns a string of the period of time in day.month.year notation.

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;AsString( );






