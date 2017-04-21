StartsAfter(  $obj) : boolean

StartsAfter() returns true, if $obj starts before the starting date of the internal representation

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1->StartsAfter( $p2 ) ) do_something( );

## Parameters

$obj	
mixed the other period of time or a cDate

## Returns

boolean —
true if $obj starts before the starting date

