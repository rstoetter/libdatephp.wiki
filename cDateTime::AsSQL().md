Method AsSQL( )
-----
```
 public   string libdatephp\cDateTime::AsSQL()
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime)
* This method is defined by [libdatephp\cDateTime](libdatephp-cDateTime)

AsSQL( ) returns the timestamp as a string in year-month-day notation

Example:

use libdatephp;

$dtm = new cDateTime( &#039;2016-12-22 05:00:00&#039; );

echo $dtm-&gt;AsSQL( );





#### Returns
    string the string representation of the timestamp




