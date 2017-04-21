EOM() : \libdatephp\cDate

EOM() aka "end of month" returns the cDate value of the day which is the last day of the month the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->EOM( )->AsSQL( );

## Returns

\libdatephp\cDate —
the last day of the month of the managed date