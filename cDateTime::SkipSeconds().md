SkipSeconds(integer  $secs) 

SkipSeconds( ) adds $secs seconds to the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

$dtm->SkipSeconds( 11 60 60 );

## Parameters

integer	$secs	
the number of seconds to add / subtract from the timestamp