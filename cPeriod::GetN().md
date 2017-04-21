GetN(  $n) : \libdatephp\cDate

GetN() returns the n-th day of the managed period of time

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $p2 = new cPeriod( new cDate( 11, 24, 2016 ), new cDate( 11, 27, 2016 ) );

echo $p1->GetN( 3 );

## Parameters

$n	
int the zero based index of the wanted day

## Returns

\libdatephp\cDate —
the nth day of the managed period of time