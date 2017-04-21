PassedYears() : integer

PassedYears() returns the full (!) years between starting date and ending date

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1->PassedYears( );

## Returns

integer —
the number of full years