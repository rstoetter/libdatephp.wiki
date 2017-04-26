Method FromTimestamp( )
-----
```
 public   mixed libdatephp\cDate::FromTimestamp($ts)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

FromTimestamp() sets the internal day according to a timestamp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromDate( 20187 );



#### Arguments
* $ts **mixed** - &lt;p&gt;int the timestamp to copy from&lt;/p&gt;



