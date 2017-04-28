Method SeekWeekday( )
-----
```
 public   mixed libdatephp\cDate::SeekWeekday(integer $weekday, integer $direction)
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SeekWeekday() seeks for the next searched weekday bidirectionally

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SeekWeekday( cDate::DOW_WEDNESDAY, cDate::SEEK_BACKWARDS ) ;



#### Arguments
* $weekday **integer** - &lt;p&gt;the weekday we are searching for const DOW_SUNDAY .. DOW_SATURDAY&lt;/p&gt;
* $direction **integer** - &lt;p&gt;constant SEEK_FORWARD or SEEK_BACKWARDS&lt;/p&gt;



See also
----------


- [[cDate::DOW()]]
