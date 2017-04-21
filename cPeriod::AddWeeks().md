AddWeeks(  $i = 1) 

AddWeeks() adds $i weeks to the boundaries. Starting date and ending date are moved

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1->AddWeeks( 4 );

## Parameters

$i	
how much weeks the managed period of time should be moved, can be negative. $i defaults to 1