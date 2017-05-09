Method NthMonth( )
-----
```
 public   integer libdatephp\cPeriod::NthMonth()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

NthMonth() returns the number of the month the ending date is calculated from the beginning of the period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;NthMonth( );





#### Returns
    integer the number of full months


See also
----------


- [[cPeriod::NthDay()]]
- [[cPeriod::NthQuarter()]]
- [[cPeriod::NthWeek()]]
- [[cPeriod::NthYear()]]
