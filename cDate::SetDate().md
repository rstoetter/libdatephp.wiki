SetDate(integer  $m, integer  $d, integer  $y) 

SetDate() sets the date

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->SetDate( 4, 21, 2012 );

## Parameters

integer	$m	
the month [1..12]

integer	$d	
the day [1..31]

integer	$y	
the year