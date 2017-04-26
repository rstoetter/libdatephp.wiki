Method PrintOn( )
-----
```
 public   mixed libdatephp\cDate::PrintOn()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

PrintOn( ) prints the managed date to a file handle - serializing

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$fh = fopen( &#039;tst.txt&#039;, &#039;w+&#039; );

$dt-&gt;PrintOn( $fh );






