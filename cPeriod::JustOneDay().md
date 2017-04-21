JustOneDay() : boolean

JustOneDay() returns true, if the starting and the ending date are the same

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

if ( $p1->JustOneDay( ) ) do_something( );

## Returns

boolean —
true, if the period of time is one day long