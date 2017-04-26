Method AsDMY( )
-----
```
 public   string libdatephp\cDateTime::AsDMY(boolean $withouttime)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime.md)

AsDMY( ) returns the timestamp as a string in day.month.year notation

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

echo $dtm-&gt;AsDMY( );



#### Arguments
* $withouttime **array(1) {
  [0] =>
  string(7) "boolean"
}
boolean** - &lt;p&gt;defaults to false. when true, then merely the date part of the timestamp will be returned&lt;/p&gt;



