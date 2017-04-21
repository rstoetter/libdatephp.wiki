LOY() : integer

LOY( ) aka "Length of year" returns the number of days in the year the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->LOY( );

## Returns

integer —
the number of days in the year of the managed date