Method AddMonths( )
-----
```
 public   mixed libdatephp\cDate::AddMonths(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AddMonths() adds / subtracts $diff months to / from the managed date. If the target month has too less days
then the target date will be set on the next fitting date in the next month: If the start date has the 31th and
is in January, then the target day will be the 3rd March, if the february has 28 days.

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddMonths( 3 )-&gt;AsSQL( );



#### Arguments
* $diff **integer** - &lt;p&gt;the number of months to add / subtract. It defaults to 1&lt;/p&gt;



See also
----------


- [[cDate::AddDays()]]
- [[cDate::AddMonths()]]
- [[cDate::AddWeeks()]]
- [[cDate::AddYears()]]
