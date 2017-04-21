IsDST() : boolean

IsDST() returns true, if the date is in DST Same as IsSommerzeit( ).

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt->IsDST( ) ) do_someting( );

## Returns

boolean —
true if the date is in DST