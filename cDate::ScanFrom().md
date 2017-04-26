Method ScanFrom( )
-----
```
 public   mixed libdatephp\cDate::ScanFrom(resource $fptr)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

ScanFrom( ) reads the managed date from a file handle - serializing

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$fh = fopen( &#039;tst.txt&#039;, &#039;r&#039; );

$dt-&gt;ScanFrom( $fh );



#### Arguments
* $fptr **array(1) {
  [0] =>
  string(8) "resource"
}
resource** - &lt;p&gt;the file handle of the file to read from&lt;/p&gt;



