FromDMY(  $str) 

FromDMY() sets the internal day according to a DMY (day,month,year) date string

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->FromDMY( '22.12.2016' );

## Parameters

$str	
string the DMY string