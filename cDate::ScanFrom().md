ScanFrom(  $fptr) 

ScanFrom( ) reads the managed date from a file handle - serializing

## Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$fh = fopen( 'tst.txt', 'r' );

$dt->ScanFrom( $fh );

## Parameters

$fptr resource the file handle to read from