Method PassedQuarters( )
-----
```
 public   integer libdatephp\cPeriod::PassedQuarters()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

PassedQuarters() returns the full (!) quarters between starting date and ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;PassedQuarters( );




See also
----------


- [[cPeriod::PassedMonths()]]
- [[cPeriod::PassedWeeks()]]
- [[cPeriod::PassedYears()]]
