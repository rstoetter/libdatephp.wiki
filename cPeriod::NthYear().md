Method NthYear( )
-----
```
 public   integer libdatephp\cPeriod::NthYear()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

NthYear() returns the number of the year the ending date is calculated from the beginning of the period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;NthYear( );





#### Returns
    integer $the number of full years


See also
----------


- [[cPeriod::NthQuarter()]]
- [[cPeriod::NthWeek()]]
- [[cPeriod::NthMonth()]]
- [[cPeriod::NthDay()]]
