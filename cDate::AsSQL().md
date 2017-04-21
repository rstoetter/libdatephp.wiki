AsSQL() : string

AsSQL() returns the SQL representation of the date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->AsSQL( );

## Returns

string —
the SQL string