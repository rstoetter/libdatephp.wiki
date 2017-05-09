Method SeekWeekday( )
-----
```
 public   mixed libdatephp\cDate::SeekWeekday(integer $weekday, integer $direction, boolean $skipper)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SeekWeekday() seeks for the next searched weekday bidirectionally. If the date is the weekday $weekday, then no the date will not move

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SeekWeekday( cDate::DOW_WEDNESDAY, cDate::SEEK_BACKWARDS ) ;



#### Arguments
* $weekday **integer** - &lt;p&gt;the weekday we are searching for const DOW_SUNDAY .. DOW_SATURDAY&lt;/p&gt;
* $direction **integer** - &lt;p&gt;constant SEEK_FORWARD or SEEK_BACKWARDS. It defualts to SEEK_FORWARD&lt;/p&gt;
* $skipper **boolean** - &lt;p&gt;if true, then the date will move 7 days in the wanted direction on the time line, when the weekday is the weekday on the first position. Defaults to false.&lt;/p&gt;



See also
----------


- [[cDate::DOW()]]
- [[cDate::Weekday()]]
