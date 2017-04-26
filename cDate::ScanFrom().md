Method ScanFrom( )
-----
```
 public   mixed libdatephp\cDate::ScanFrom()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

ScanFrom( ) reads the managed date from a file handle - serializing

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$fh = fopen( &#039;tst.txt&#039;, &#039;r&#039; );

$dt-&gt;ScanFrom( $fh );






