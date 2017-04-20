Year() : integer

Year( ) returns the four-digit year part of the timestamp

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->Year( );

## Returns

integer —
the year part of the timestamp