Method Contains( )
-----
```
 public   boolean libdatephp\cPeriod::Contains(mixed $obj)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

Contains() returns true, if $obj is part of the managed period of time

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;Contains( $p2 ) ) do_something( );



#### Arguments
* $obj **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;the other period of time or a cDate&lt;/p&gt;



