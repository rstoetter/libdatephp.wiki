Method Skip( )
-----
```
 public   mixed libdatephp\cDate::Skip(integer $count)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

Skip() adds / subtracts $count days to / from  the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;Skip( -14 );



#### Arguments
* $count **integer** - &lt;p&gt;the number  of days to add / subtract from the date&lt;/p&gt;



See also
----------


- [[cDate::Dec()]]
- [[cDate::Inc()]]
- [[cDate::Skip()]]
