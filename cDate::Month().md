Month() : integer

Month() returns the month part of the date without leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->Month( );

## Returns

integer —
the month without leading zeroes