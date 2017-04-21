gt(mixed  $cmp) : boolean

gt() aka "greater than" returns true, if the date is after $cmp

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->gt( cDate( ) ) ) do_someting( );

## Parameters

mixed	$cmp	
timestamp or cDate

## Returns

boolean —
returns true, if the managed date comes after $cmp