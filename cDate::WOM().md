WOM() : integer

WOM() returns the Nuber of the week in the month the date belongs to.

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->WOM( );

## Returns

integer —
the number of he week in the month