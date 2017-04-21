SameStart(  $obj) : boolean

SameStart() returns true, if $obj has the same starting date

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1->SameStart( $p2 ) ) do_something( );

## Parameters

$obj	
mixed the other period of time or a cDate

## Returns

boolean —
true if both starting dates are equal