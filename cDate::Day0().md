Day0() : string

Day0() returns the day part of the date with leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->Day0( );

## Returns

string —
the day part with leading zeroes