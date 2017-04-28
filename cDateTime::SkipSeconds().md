Method SkipSeconds( )
-----
```
 public   mixed libdatephp\cDateTime::SkipSeconds(integer $secs)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime)
* This method is defined by [libdatephp\cDateTime](libdatephp-cDateTime)

SkipSeconds( ) adds $secs seconds to the timestamp

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

$dtm-&gt;SkipSeconds( 11 * 60 * 60  );



#### Arguments
* $secs **integer** - &lt;p&gt;the number of seconds to add / subtract from the timestamp&lt;/p&gt;





