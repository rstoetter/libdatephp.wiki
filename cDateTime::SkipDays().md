Method SkipDays( )
-----
```
 public   mixed libdatephp\cDateTime::SkipDays(integer $days)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime.md)

SkipDays( ) adds $days days to the timestamp

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

$dtm-&gt;SkipDays( 14 );



#### Arguments
* $days **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the number of days to add / subtract from the timestamp&lt;/p&gt;



