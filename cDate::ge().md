ge(mixed  $cmp) : boolean

ge() aka "greater equal" returns true, if the date is the same as $cmp or comes after $cmp

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->ge( cDate( ) ) ) do_someting( );

## Parameters

mixed	$cmp	
timestamp or cDate

## Returns

boolean —
returns true, if the managed date is the same as $cmp or comes after $cmp