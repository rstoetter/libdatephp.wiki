Method Day( )
-----
```
 public   integer libdatephp\cDate::Day()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

Day() returns the day part of the date without leading zeroes

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;Day(  );





#### Returns
    integer the day part without leading zeroes


See also
----------


- [[cDate::Month0()]]
- [[cDate::Month()]]
- [[cDate::Day0()]]
- [[cDate::Day()]]
- [[cDate::Year()]]
- [[cDate::TimeStamp()]]
