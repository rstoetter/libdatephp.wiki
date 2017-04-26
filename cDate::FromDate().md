Method FromDate( )
-----
```
 public   mixed libdatephp\cDate::FromDate()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

FromDate() sets the internal day according to another cDate

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromDate( new cDate( 1, 11, 2014 ) );






