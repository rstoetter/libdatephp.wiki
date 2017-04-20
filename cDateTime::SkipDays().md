SkipDays(integer  $days) 

SkipDays( ) adds $days days to the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

$dtm->SkipDays( 14 );

## Parameters

integer	$days	
the number of days to add / subtract from the timestamp