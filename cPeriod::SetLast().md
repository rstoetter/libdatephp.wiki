Method SetLast( )
-----
```
 public   mixed libdatephp\cPeriod::SetLast($oLast)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

SetFirst() sets the ending date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;SetLast( new cDate( 12, 23, 2017 ) );



#### Arguments
* $oLast **mixed**





