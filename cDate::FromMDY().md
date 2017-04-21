FromMDY(  $str) 

FromMDY() sets the internal day according to a MDY (month, day, year) date string

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->FromMDY( '12-22-2016' );

## Parameters

$str	
string the MDY string