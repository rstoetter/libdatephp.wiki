Method AddYears( )
-----
```
 public   mixed libdatephp\cDate::AddYears(integer $diff)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

AddYears() adds / subtracts $diff years to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddYears( - 2 )-&gt;AsSQL( );



#### Arguments
* $diff **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the number of years to add / subtract&lt;/p&gt;



