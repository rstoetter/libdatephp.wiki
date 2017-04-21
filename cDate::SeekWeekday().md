SeekWeekday(integer  $weekday, integer  $direction) 

SeekWeekday() seeks for the next searched weekday bidirectionally

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt->SeekWeekday( cDate::DOW_WEDNESDAY, cDate::SEEK_BACKWARDS ) ;

## Parameters

integer	$weekday	
the weekday we are searching for const DOW_SUNDAY .. DOW_SATURDAY

integer	$direction	
constant SEEK_FORWARD or SEEK_BACKWARDS