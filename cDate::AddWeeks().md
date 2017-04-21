AddWeeks(integer  $diff) 

AddWeeks() adds / subtracts $diff weeks to / from the managed date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->AddWeeks( 7 )->AsSQL( );

## Parameters

integer	$diff	
the number of weeks to add / subtract