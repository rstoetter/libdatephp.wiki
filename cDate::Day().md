Day() : integer

Day() returns the day part of the date without leading zeroes

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->Day( );

## Returns

integer —
the day part without leading zeroes