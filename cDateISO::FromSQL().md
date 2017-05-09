Method FromSQL( )
-----
```
 public   mixed libdatephp\cDate::FromSQL($str)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

FromSQL() sets the internal day according to a SQL date string

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromSQL( &#039;2017-12-22&#039; );



#### Arguments
* $str **mixed** - &lt;p&gt;string the SQL string&lt;/p&gt;



See also
----------


- [[cDate::FromDMY()]]
- [[cDate::FromDate()]]
- [[cDate::FromMDY()]]
- [[cDate::FromSQL()]]
