PrintOn(  $fptr) 

PrintOn() writes the starting and the ending date to the file pointer $fptr

## Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$fptr = fopen( 'test.txt', 'w+' );

$p1->printOn( $fptr );

## Parameters

$fptr	
resource the file handle of the output file