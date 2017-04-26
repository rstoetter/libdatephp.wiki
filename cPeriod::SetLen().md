Method SetLen( )
-----
```
 public   mixed libdatephp\cPeriod::SetLen(integer $len)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

SetLen() sets the ending date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;SetLen( 14 );



#### Arguments
* $len **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the new ending date of the period of time&lt;/p&gt;



