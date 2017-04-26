Method SetDate( )
-----
```
 public   mixed libdatephp\cDate::SetDate(integer $m, integer $d, integer $y)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

SetDate() sets the date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SetDate( 4, 21, 2012 );



#### Arguments
* $m **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the month [1..12]&lt;/p&gt;
* $d **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the day [1..31]&lt;/p&gt;
* $y **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the year&lt;/p&gt;



