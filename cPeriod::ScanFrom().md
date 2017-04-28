Method ScanFrom( )
-----
```
 public   mixed libdatephp\cPeriod::ScanFrom(resource $fptr)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

SanPrintOn() reads the starting and the ending date from the file pointer $fptr

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$fptr = fopen( &#039;test.txt&#039;, &#039;r&#039; );

$p1-&gt;ScanFrom( $fptr );



#### Arguments
* $fptr **resource** - &lt;p&gt;the file handle of the input file&lt;/p&gt;





