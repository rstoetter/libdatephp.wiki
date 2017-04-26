Method AddDays( )
-----
```
 public   mixed libdatephp\cDate::AddDays(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

AddDays() adds / subtracts $diff days to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddDays( 12 )-&gt;AsSQL( );



#### Arguments
* $diff **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the number of days to add / subtract&lt;/p&gt;



