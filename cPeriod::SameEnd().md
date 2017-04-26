Method SameEnd( )
-----
```
 public   boolean libdatephp\cPeriod::SameEnd()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

SameEnd() returns true, if $obj has the same ending date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;SameEnd( $p2 ) ) do_something( );






