Method FromSQL( )
-----
```
 public   mixed libdatephp\cDate::FromSQL($str)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

FromSQL() sets the internal day according to a SQL date string

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromSQL( &#039;2017-12-22&#039; );



#### Arguments
* $str **mixed** - &lt;p&gt;string the SQL string&lt;/p&gt;



