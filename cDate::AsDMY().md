AsDMY() : string

AsDMY() returns the DMY (day, month, year) representation of the date without leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->AsDMY( );

## Returns

string —
the DMY string