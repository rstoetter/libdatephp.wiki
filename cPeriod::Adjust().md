Method Adjust( )
-----
```
 public   mixed libdatephp\cPeriod::Adjust(mixed $p)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

Adjust() sets the boundaries of $p

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

echo $p1-&gt;Adjust( $p2 );



#### Arguments
* $p **mixed** - &lt;p&gt;the cDate or cPeriod where the new setting should be taken from&lt;/p&gt;





