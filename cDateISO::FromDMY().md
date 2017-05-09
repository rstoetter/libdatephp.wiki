Method FromDMY( )
-----
```
 public   mixed libdatephp\cDate::FromDMY($str)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

FromDMY() sets the internal day according to a DMY (day,month,year) date string

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromDMY( &#039;22.12.2016&#039; );



#### Arguments
* $str **mixed** - &lt;p&gt;string the DMY string&lt;/p&gt;



See also
----------


- [[cDate::FromDMY()]]
- [[cDate::FromDate()]]
- [[cDate::FromMDY()]]
- [[cDate::FromSQL()]]
