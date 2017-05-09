Method AddWeeks( )
-----
```
 public   mixed libdatephp\cDate::AddWeeks(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AddWeeks() adds / subtracts $diff weeks to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddWeeks( 7 )-&gt;AsSQL( );



#### Arguments
* $diff **integer** - &lt;p&gt;the number of weeks to add / subtract. It defaults to 1&lt;/p&gt;



See also
----------


- [[cDate::AddDays()]]
- [[cDate::AddMonths()]]
- [[cDate::AddWeeks()]]
- [[cDate::AddYears()]]
