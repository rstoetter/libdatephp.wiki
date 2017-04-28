Method FromDate( )
-----
```
 public   mixed libdatephp\cDate::FromDate($obj)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

FromDate() sets the internal day according to another cDate

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromDate( new cDate( 1, 11, 2014 ) );



#### Arguments
* $obj **mixed** - &lt;p&gt;cDate the cDate to copy from&lt;/p&gt;



See also
----------


- [[cDate::FromSQL()]]
- [[cDate::FromDate()]]
- [[cDate::FromDMY()]]
- [[cDate::FromMDY()]]
