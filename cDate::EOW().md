EOW() : \libdatephp\cDate

EOW() aka "end of week" returns the cDate value of the day which is the last day ( saturday ) of the week the managed date is in

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt->EOW( )->AsSQL( );

## Returns

\libdatephp\cDate —
the last day of the week of the managed date