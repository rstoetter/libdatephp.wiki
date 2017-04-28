Method FromAnyString( )
-----
```
 public   mixed libdatephp\cDateTime::FromAnyString($str)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime)
* This method is defined by [libdatephp\cDateTime](libdatephp-cDateTime)

FromAnyString( ) sets the timestamp to the value represented by a string. The method decides automatically, which format the user has chosen

Example:

use libdatephp;

$dtm1 = new cDateTime( &#039;22.12.2016 05:00:00&#039; );

$dtm2 = new cDateTime( &#039;12/22/2016 05:00:00&#039; );

$dtm3 = new cDateTime( &#039;2016-12-22 05:00:00&#039; );



#### Arguments
* $str **mixed**





