AddDays(integer  $diff) 

AddDays() adds / subtracts $diff days to / from the managed date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->AddDays( 12 )->AsSQL( );

## Parameters

integer	$diff	
the number of days to add / subtract