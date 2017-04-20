Minute() : integer

Minute( ) returns the minutes part of the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->Minute( );

## Returns

integer —
the minutes part of the timestamp