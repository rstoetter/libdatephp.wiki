Method NthQuarter( )
-----
```
 public   integer libdatephp\cPeriod::NthQuarter()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

NthQuarter() returns the number of the quarter the ending date is calculated from the beginning of the period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;NthQuarter( );




See also
----------


- [[cPeriod::NthMonth()]]
- [[cPeriod::NthWeek()]]
- [[cPeriod::NthYear()]]
- [[cPeriod::NthDay()]]
