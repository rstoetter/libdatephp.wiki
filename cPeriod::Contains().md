Contains(  $obj) : boolean

Contains() returns true, if $obj is part of the managed period of time

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 23, 2016 ) );

if ( $p1->Contains( $p2 ) ) do_something( );

## Parameters

$obj	
mixed the other period of time or a cDate

## Returns

boolean —
true if the managed period of time contains $obj