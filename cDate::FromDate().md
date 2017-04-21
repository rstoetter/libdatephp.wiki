FromDate(  $obj) 

FromDate() sets the internal day according to another cDate

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->FromDate( new cDate( 1, 11, 2014 ) );

## Parameters

$obj	
cDate the cDate to copy from