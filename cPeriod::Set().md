Set(  $oFirst,   $oLast) 

Set() changes the values of the period of time

# Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p->Set( new cDate( 11, 23, 2017 ), new cDate( 11, 27, 2017 ) );

# Parameters

$oFirst	
cDate the starting point of the period of time

$oLast	
cDate the ending date of the period of time