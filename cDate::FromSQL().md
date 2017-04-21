FromSQL(  $str) 

FromSQL() sets the internal day according to a SQL date string

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->FromSQL( '2017-12-22' );

## Parameters

$str	
string the SQL string