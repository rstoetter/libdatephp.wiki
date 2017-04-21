PassedMonths() : integer

PassedMonths() returns the full (!) months between starting date and ending date

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1->PassedMonths( );

## Returns

integer —
the number of full months