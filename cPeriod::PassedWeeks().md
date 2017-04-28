Method PassedWeeks( )
-----
```
 public   integer libdatephp\cPeriod::PassedWeeks()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

PassedWeeks() returns the full (!) weeks between starting date and ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;PassedWeeks( );





#### Returns
    integer the number of full weeks


See also
----------


- [[cPeriod::PassedQuarters()]]
- [[cPeriod::PassedMonths()]]
- [[cPeriod::PassedYears()]]
