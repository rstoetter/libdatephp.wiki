Hour() : integer

Hour( ) returns the hour part of the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->Hour( );

## Returns

integer —
the hour part of the timestamp