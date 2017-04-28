Method GoEOW( )
-----
```
 public   mixed libdatephp\cPeriod::GoEOW()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GoEOW() moves the whole managed period of time to the end of the week of the starting date
starting and ending date are changed  and the length of the period of time will be kept.

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p1-&gt;GoEOW( );








