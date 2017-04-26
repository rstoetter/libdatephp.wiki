Method EndsBefore( )
-----
```
 public   boolean libdatephp\cPeriod::EndsBefore()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

EndsBefore() returns true, if $obj ends after the ending date of the internal representation

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;EndsBefore( $p2 ) ) do_something( );






