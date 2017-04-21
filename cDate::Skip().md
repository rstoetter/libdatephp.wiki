Skip(integer  $count = 1) 

Skip() adds / subtracts $count days to / from the managed date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->Skip( -14 );

## Parameters

integer	$count	
the number of days to add / subtract from the date