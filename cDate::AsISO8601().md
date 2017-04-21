AsISO8601() : string

AsISO8601() returns the ISO representation of the date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->AsISO8601( );

## Returns

string —
the date string in ISO format