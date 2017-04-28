Method GoBOM( )
-----
```
 public   mixed libdatephp\cPeriod::GoBOM()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GoBOM() moves the whole managed period of time to the beginning of the month (the first of the month ) of the
starting date. Starting and ending date are changed  and the length of the period of time will be kept.

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p1-&gt;GoBOM( );








