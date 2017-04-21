SameEnd(  $obj) : boolean

SameEnd() returns true, if $obj has the same ending date

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1->SameEnd( $p2 ) ) do_something( );

## Parameters

$obj	
mixed the other period of time or a cDate

## Returns

boolean —
true if both ending dates are equal