LOM() : integer

LOW( ) aka "Length of month" returns the number of days in the month the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->LOM( );

## Returns

integer —
the number of days in the month of the managed date