Method Overlaps( )
-----
```
 public   boolean libdatephp\cPeriod::Overlaps(mixed $obj)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

Overlaps() returns true, if $obj overlaps of the managed period of time. Overlapping means, that a part of $obj
lies within the boundaries of the managed period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

if ( $p1-&gt;Overlaps( $p2 ) ) do_something( );



#### Arguments
* $obj **mixed** - &lt;p&gt;the other period of time or a cDate&lt;/p&gt;


#### Returns
    boolean true if the managed period overlaps $obj




