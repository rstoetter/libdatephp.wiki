SetLen(  $len) 

SetLen() sets the ending date of the period of time

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p->SetLen( 14 );

## Parameters

$len	
the new length of the period of time