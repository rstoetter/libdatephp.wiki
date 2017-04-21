Skip(  $i = 1) 

Skip() moves the boundaries for $i days. Starting date and ending date are moved

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p1->Skip( -14 );

## Parameters

$i	
how much days the managed period of time should be moved, can be negative. $i defaults to 1 day