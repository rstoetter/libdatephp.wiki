BOM() : \libdatephp\cDate

BOM() aka "bottom of month" returns the cDate value of the day which is the first day ( 1 st ) of the month the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->BOM( )->AsSQL( );

## Returns

\libdatephp\cDate —
the first day of the month of the managed date