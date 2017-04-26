Method Set( )
-----
```
 public   mixed libdatephp\cPeriod::Set(\libdatephp\cDate $oFirst, \libdatephp\cDate $oLast)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Set() changes the values of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;Set( new cDate( 11, 23, 2017 ), new cDate( 11, 27, 2017 ) );



#### Arguments
* $oFirst **array(1) {
  [0] =>
  string(36) "[libdatephp\cDate](libdatephp-cDate)"
}
[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;the starting point of the period of time&lt;/p&gt;
* $oLast **array(1) {
  [0] =>
  string(36) "[libdatephp\cDate](libdatephp-cDate)"
}
[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;the ending date of the period of time&lt;/p&gt;



