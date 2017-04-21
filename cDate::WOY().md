WOY() : integer

WOY() returns the Nuber of the week in the year the date belongs to. Same as NOW()

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->WOY( );

## Returns

integer —
the number of he week