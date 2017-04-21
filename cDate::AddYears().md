AddYears(integer  $diff = 1) 

AddYears() adds / subtracts $diff years to / from the managed date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->AddYears( - 2 )->AsSQL( );

## Parameters

integer	$diff	
the number of years to add / subtract