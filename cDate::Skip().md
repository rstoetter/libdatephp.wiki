Method Skip( )
-----
```
 public   mixed libdatephp\cDate::Skip(integer $count)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

Skip() adds / subtracts $count days to / from  the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;Skip( -14 );



#### Arguments
* $count **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the number  of days to add / subtract from the date&lt;/p&gt;



