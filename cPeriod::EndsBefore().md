Method EndsBefore( )
-----
```
 public   boolean libdatephp\cPeriod::EndsBefore(mixed $obj)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

EndsBefore() returns true, if $obj ends after the ending date of the internal representation

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;EndsBefore( $p2 ) ) do_something( );



#### Arguments
* $obj **mixed** - &lt;p&gt;the other period of time or a cDate&lt;/p&gt;


#### Returns
    boolean true if $obj ends after the starting date




