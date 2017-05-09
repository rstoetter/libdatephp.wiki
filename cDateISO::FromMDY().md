Method FromMDY( )
-----
```
 public   mixed libdatephp\cDate::FromMDY($str)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

FromMDY() sets the internal day according to a MDY (month, day, year) date string

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;FromMDY( &#039;12-22-2016&#039; );



#### Arguments
* $str **mixed** - &lt;p&gt;string the MDY string&lt;/p&gt;



See also
----------


- [[cDate::FromDMY()]]
- [[cDate::FromDate()]]
- [[cDate::FromMDY()]]
- [[cDate::FromSQL()]]
