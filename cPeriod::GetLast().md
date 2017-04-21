GetLast() : \libdatephp\cDate

GetLast() returns the ending date of the period of time

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p->GetLast( )->AsSQL( );

## Returns

\libdatephp\cDate —
a cDate value