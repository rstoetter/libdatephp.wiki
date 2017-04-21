eq(mixed  $cmp) : boolean

eq() aka "equals" returns true, if the date is the same as the date in the parameter

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->eq( cDate( ) ) ) do_someting( );

## Parameters

mixed	$cmp	
timestamp or cDate

## Returns

boolean —
returns true, if both dates are equal