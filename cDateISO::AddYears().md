Method AddYears( )
-----
```
 public   mixed libdatephp\cDate::AddYears(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AddYears() adds / subtracts $diff years to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddYears( - 2 )-&gt;AsSQL( );



#### Arguments
* $diff **integer** - &lt;p&gt;the number of years to add / subtract&lt;/p&gt;



See also
----------


- [[cDate::AddDays()]]
- [[cDate::AddMonths()]]
- [[cDate::AddWeeks()]]
- [[cDate::AddYears()]]
