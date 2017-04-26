Method AddWeeks( )
-----
```
 public   mixed libdatephp\cDate::AddWeeks(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

AddWeeks() adds / subtracts $diff weeks to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddWeeks( 7 )-&gt;AsSQL( );



#### Arguments
* $diff **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the number of weeks to add / subtract&lt;/p&gt;



