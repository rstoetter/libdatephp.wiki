GetDiff()

GetDiff() : integer

GetDiff() returns the difference between the starting and the ending date The function returns 0, if both dates have the same date

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p->GetDiff( );

## Returns

integer —
the difference of the period of time in days