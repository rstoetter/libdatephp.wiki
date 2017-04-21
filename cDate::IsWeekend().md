IsWeekend() : boolean

IsWeekend() returns true, if the date is a weekend

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->IsWeekend( ) ) do_someting( );

## Returns

boolean —
true, if the date is weekend