Method FromAnyString( )
-----
```
 public   mixed libdatephp\cDate::FromAnyString(string $str)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

The method FromAnyString( ) sets the internal date according to the string $str. It recognizes the input format
( MDY, SQL, DMY ) automatically.

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromAnyString( &#039;01.01.2017&#039; );
$dt-&gt;FromAnyString( &#039;2017-12-31&#039; );



#### Arguments
* $str **string** - &lt;p&gt;the string with the date&lt;/p&gt;



See also
----------


- [[cDate::FromSQL()]]
- [[cDate::FromMDY()]]
- [[cDate::FromDMY()]]
