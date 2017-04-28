Method PassedYears( )
-----
```
 public   integer libdatephp\cPeriod::PassedYears()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

PassedYears() returns the full (!) years between starting date and ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;PassedYears( );





#### Returns
    integer the number of full years


See also
----------


- [[cPeriod::PassedQuarters()]]
- [[cPeriod::PassedWeeks()]]
- [[cPeriod::PassedMonths()]]
