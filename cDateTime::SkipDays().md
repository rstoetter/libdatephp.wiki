Method SkipDays( )
-----
```
 public   mixed libdatephp\cDateTime::SkipDays(integer $days)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime)
* This method is defined by [libdatephp\cDateTime](libdatephp-cDateTime)

SkipDays( ) adds $days days to the timestamp

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

$dtm-&gt;SkipDays( 14 );



#### Arguments
* $days **integer** - &lt;p&gt;the number of days to add / subtract from the timestamp&lt;/p&gt;





