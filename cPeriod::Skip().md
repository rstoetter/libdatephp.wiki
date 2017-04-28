Method Skip( )
-----
```
 public   mixed libdatephp\cPeriod::Skip(integer $i)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

Skip() moves the boundaries for $i days. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;Skip( -14 );



#### Arguments
* $i **integer** - &lt;p&gt;how much days the managed period of time should be moved, can be negative. $i defaults to 1 day&lt;/p&gt;





