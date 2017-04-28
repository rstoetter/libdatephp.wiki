Method NthQuarter( )
-----
```
 public   integer libdatephp\cPeriod::NthQuarter()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

NthQuarter() returns the number of the quarter the ending date is calculated from the beginning of the period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;NthQuarter( );





#### Returns
    integer the number of full quarters


See also
----------


- [[cPeriod::NthMonth()]]
- [[cPeriod::NthWeek()]]
- [[cPeriod::NthYear()]]
- [[cPeriod::NthDay()]]
