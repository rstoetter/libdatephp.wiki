Method GetWeekdayCount( )
-----
```
 public   integer libdatephp\cPeriod::GetWeekdayCount()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GetWeekdayCount() returns the number of weekdays between the starting and the ending date

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetWeekdayCount( );





#### Returns
    integer the number of weekdays in the period of time in days




