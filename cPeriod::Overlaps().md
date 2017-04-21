## Overlaps(  $obj) : boolean
Overlaps() returns true, if $obj overlaps of the managed period of time. Overlapping means, that a part of $obj lies within the boundaries of the managed period of time

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

if ( $p1->Overlaps( $p2 ) ) do_something( );

## Parameters

$obj	
mixed the other period of time or a cDate

## Returns

boolean —
true if the managed period overlaps $obj