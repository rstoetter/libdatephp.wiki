NOW() : integer

NOW() returns the Nuber of the week in the year the date belongs to. Same as WOY()

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->NOW( );

## Returns

integer —
the number of he week