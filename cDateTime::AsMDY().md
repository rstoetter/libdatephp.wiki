Method AsMDY( )
-----
```
 public   string libdatephp\cDateTime::AsMDY(boolean $withouttime)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime)
* This method is defined by [libdatephp\cDateTime](libdatephp-cDateTime)

AsMDY( ) returns the timestamp as a string in month/day/year notation

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

echo $dtm-&gt;AsMDY( );



#### Arguments
* $withouttime **boolean** - &lt;p&gt;defaults to false. when true, then merely the date part of the timestamp will be returned&lt;/p&gt;


#### Returns
    string the string representation of the timestamp




