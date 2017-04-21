SetLast(  $oLast) 

SetFirst() sets the ending date of the period of time

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$p->SetLast( new cDate( 12, 23, 2017 ) );

## Parameters 

$oLast
the new value for the ending date

$oLast