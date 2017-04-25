<<<<<<< HEAD
Method Reset( )
===============
 public   mixed libdatephp\cDateStrategy::Reset()

* Namespace : libdatephp
* Class name: cDateStrategyDaily

The method Reset( ) resets the start date to today and sets the and date to null






=======
method StartsBefore( )
===============
 public   boolean libdatephp\cPeriod::StartsBefore($obj)

* Namespace: libdatephp
* Class name: cPeriod
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod.md)

StartsBefore() returns true, if $obj starts after the starting date of the internal representation

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );
$p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1-&gt;StartsBefore( $p2 ) ) do_something( );
>>>>>>> 5cfa67080da6e3e78b002cd28358d7b6c89dddb8

