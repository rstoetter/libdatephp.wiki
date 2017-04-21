AsRFC2822() : string

AsRFC2822() returns the RFC representation of the date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->AsRFC2822( );

## Returns

string —
the date string with am/pm
