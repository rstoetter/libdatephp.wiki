Method PrintOn( )
-----
```
 public   mixed libdatephp\cPeriod::PrintOn()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

PrintOn() writes the starting and the ending date to the file pointer $fptr

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$fptr = fopen( &#039;test.txt&#039;, &#039;w+&#039; );

$p1-&gt;printOn( $fptr );




See also
----------


- [[cPeriod::ScanFrom()]]
