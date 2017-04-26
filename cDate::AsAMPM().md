Method AsAMPM( )
-----
```
 public   string libdatephp\cDate::AsAMPM()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

AsAMPM() returns the representation of the date - with AM (ante meridiem) / PM (post meridiem) in uppercase

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsAMPM( );






