SetFirst(  $oFirst) 

SetFirst() sets the starting date of the period of time

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p->SetFirst( new cDate( 11, 23, 2017 ) );

## Parameters

$oFirst	
cDate the new starting date of the period of time