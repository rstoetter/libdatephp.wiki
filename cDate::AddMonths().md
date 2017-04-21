AddMonths(integer  $diff) 

AddMonths() adds / subtracts $diff months to / from the managed date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->AddMonths( 3 )->AsSQL( );

## Parameters

integer	$diff	
the number of months to add / subtract