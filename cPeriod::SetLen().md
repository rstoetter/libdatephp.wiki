Method SetLen( )
-----
```
 public   mixed libdatephp\cPeriod::SetLen(integer $len)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

SetLen() sets the ending date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p-&gt;SetLen( 14 );



#### Arguments
* $len **integer** - &lt;p&gt;the new ending date of the period of time&lt;/p&gt;





