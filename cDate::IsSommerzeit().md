IsSommerzeit() : boolean

IsSommerzeit() returns true, if the date is in DST Same as IsDST( ).

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->IsSommerzeit( ) ) do_someting( );

## Returns

boolean —
true if the date is in DST