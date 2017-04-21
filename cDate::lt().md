lt(mixed  $cmp) : boolean

lt() aka "less than" returns true, if the date is before the date $cmp

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->lt( cDate( ) ) ) do_someting( );

## Parameters

mixed	$cmp	
timestamp or cDate

## Returns

boolean —
returns true, if the managed date comes before $cmp