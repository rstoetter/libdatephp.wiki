GetFirst() : \libdatephp\cDate

GetFirst() returns the starting date of the period of time

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p->GetFirst( )->AsSQL( );

## Returns

\libdatephp\cDate —
a cDate value