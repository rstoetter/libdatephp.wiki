Method PrintOn( )
-----
```
 public   mixed libdatephp\cPeriod::PrintOn(resource $fptr)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

PrintOn() writes the starting and the ending date to the file pointer $fptr

Example:

use libdatephp;

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

$fptr = fopen( &#039;test.txt&#039;, &#039;w+&#039; );

$p1-&gt;printOn( $fptr );



#### Arguments
* $fptr **resource** - &lt;p&gt;the file handle of the output file&lt;/p&gt;



See also
----------


- [[cPeriod::ScanFrom()]]
