AsSQL() : string

AsSQL( ) returns the timestamp as a string in year-month-day notation

## Example:

use libdatephp;

$dtm = new cDateTime( '2016-12-22 05:00:00' );

echo $dtm->AsSQL( );

# Returns

string —
the string representation of the timestamp