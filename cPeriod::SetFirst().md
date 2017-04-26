Method SetFirst( )
-----
```
 public   mixed libdatephp\cPeriod::SetFirst(\libdatephp\cDate $oFirst)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

SetFirst() sets the starting date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;SetFirst( new cDate( 11, 23, 2017 ) );



#### Arguments
* $oFirst **array(1) {
  [0] =>
  string(36) "[libdatephp\cDate](libdatephp-cDate)"
}
[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;the new starting date of the period of time&lt;/p&gt;



