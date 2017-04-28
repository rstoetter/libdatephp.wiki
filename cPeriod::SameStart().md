Method SameStart( )
-----
```
 public   boolean libdatephp\cPeriod::SameStart(mixed $obj)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

SameStart() returns true, if $obj has the same starting date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;SameStart( $p2 ) ) do_something( );



#### Arguments
* $obj **mixed** - &lt;p&gt;the other period of time or a cDate&lt;/p&gt;


#### Returns
    boolean true if both starting dates are equal




