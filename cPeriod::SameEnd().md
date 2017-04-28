Method SameEnd( )
-----
```
 public   boolean libdatephp\cPeriod::SameEnd(mixed $obj)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

SameEnd() returns true, if $obj has the same ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;SameEnd( $p2 ) ) do_something( );



#### Arguments
* $obj **mixed** - &lt;p&gt;the other period of time or a cDate&lt;/p&gt;


#### Returns
    boolean true if both ending dates are equal




