Method AddMonths( )
-----
```
 public   mixed libdatephp\cDate::AddMonths(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)

AddMonths() adds / subtracts $diff months to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddMonths( 3 )-&gt;AsSQL( );



#### Arguments
* $diff **integer** - &lt;p&gt;the number of months to add / subtract&lt;/p&gt;





