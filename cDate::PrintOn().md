PrintOn(  $fptr) 

PrintOn( ) prints the managed date to a file handle - serializing

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$fh = fopen( 'tst.txt', 'w+' );

$dt->PrintOn( $fh );

Parameters

$fptr resource the file handle to write to