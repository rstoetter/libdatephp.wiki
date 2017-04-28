Method AddWeeks( )
-----
```
 public   mixed libdatephp\cPeriod::AddWeeks(integer $i)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

AddWeeks() adds $i weeks to the boundaries. Starting date and ending date are moved

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1-&gt;AddWeeks( 4 );



#### Arguments
* $i **integer** - &lt;p&gt;how much weeks the managed period of time should be moved, can be negative. $i defaults to 1&lt;/p&gt;





