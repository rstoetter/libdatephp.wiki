Method PassedWeeks( )
-----
```
 public   integer libdatephp\cPeriod::PassedWeeks()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

PassedWeeks() returns the full (!) weeks between starting date and ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;PassedWeeks( );




See also
----------


- [[cPeriod::PassedQuarters()]]
- [[cPeriod::PassedMonths()]]
- [[cPeriod::PassedYears()]]
