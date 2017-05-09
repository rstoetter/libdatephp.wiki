Method AddDays( )
-----
```
 public   mixed libdatephp\cDate::AddDays(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AddDays() adds / subtracts $diff days to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddDays( 12 )-&gt;AsSQL( );



#### Arguments
* $diff **integer** - &lt;p&gt;the number of days to add / subtract. It defaults to 1&lt;/p&gt;



See also
----------


- [[cDate::AddDays()]]
- [[cDate::AddMonths()]]
- [[cDate::AddWeeks()]]
- [[cDate::AddYears()]]
