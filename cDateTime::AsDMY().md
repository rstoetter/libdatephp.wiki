AsDMY(boolean  $withouttime = false) : string

AsDMY( ) returns the timestamp as a string in day.month.year notation

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->AsDMY( );

## Parameters

boolean	$withouttime	
defaults to false. when true, then merely the date part of the timestamp will be returned

## Returns

string —
the string representation of the timestamp