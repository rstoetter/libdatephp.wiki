Method GoEOQ( )
-----
```
 public   mixed libdatephp\cPeriod::GoEOQ()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

GoEOQ() moves the whole managed period of time to the end of the quarter (the last day of the month ) of the
starting date. Starting and ending date are changed  and the length of the period of time will be kept.

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p1-&gt;GoEOQ( );






