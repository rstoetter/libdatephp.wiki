AsMDY() : string

AsMDY() returns the MDY (month, day, year) representation of the date without leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->AsMDY( );

## Returns

string —
the MDY string