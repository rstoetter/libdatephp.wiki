Method SkipSeconds( )
-----
```
 public   mixed libdatephp\cDateTime::SkipSeconds()
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime.md)

SkipSeconds( ) adds $secs seconds to the timestamp

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

$dtm-&gt;SkipSeconds( 11 * 60 * 60  );






