EOQ() : \libdatephp\cDate

EOQ() aka "bottom of quarter" returns the cDate value of the day which is the last day of the quarter the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->EOQ( )->AsSQL( );

## Returns

\libdatephp\cDate —
the first day of the quarter of the managed date