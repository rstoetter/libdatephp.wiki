Second() : integer

Second( ) returns the seconds part of the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->Second( );

## Returns

integer —
the seconds part of the timestamp