Method PassedMonths( )
-----
```
 public   integer libdatephp\cPeriod::PassedMonths()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

PassedMonths() returns the full (!) months between starting date and ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;PassedMonths( );





#### Returns
    integer the number of full months


See also
----------


- [[cPeriod::PassedQuarters()]]
- [[cPeriod::PassedWeeks()]]
- [[cPeriod::PassedYears()]]
