Method FromMDY( )
-----
```
 public   mixed libdatephp\cDate::FromMDY()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

FromMDY() sets the internal day according to a MDY (month, day, year) date string

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromMDY( &#039;12-22-2016&#039; );






