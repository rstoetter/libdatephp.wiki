Method SeekWeekday( )
-----
```
 public   mixed libdatephp\cDate::SeekWeekday()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

SeekWeekday() seeks for the next searched weekday bidirectionally

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SeekWeekday( cDate::DOW_WEDNESDAY, cDate::SEEK_BACKWARDS ) ;






