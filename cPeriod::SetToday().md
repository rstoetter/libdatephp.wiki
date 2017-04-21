SetToday() 

SetToday() sets the starting and the ending date of the period of time to the actual dae

# Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p->SetToday( );