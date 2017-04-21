Month0() : string

Month0() returns the month part of the date with leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->Month0( );

## Returns

string —
the month part with leading zeroes