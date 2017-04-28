Method NthDay( )
-----
```
 public   integer libdatephp\cPeriod::NthDay()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

NthDay() returns the number of the day the ending date is calculated from the beginning of the period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;NthDay( );





#### Returns
    integer the number of full days


See also
----------


- [[cPeriod::NthQuarter()]]
- [[cPeriod::NthWeek()]]
- [[cPeriod::NthYear()]]
