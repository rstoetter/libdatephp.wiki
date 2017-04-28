Method Month( )
-----
```
 public   integer libdatephp\cDate::Month()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

Month() returns the month part of the date without leading zeroes

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;Month(  );





#### Returns
    integer the month without leading zeroes


See also
----------


- [[cDate::Month0()]]
- [[cDate::Month()]]
- [[cDate::Day0()]]
- [[cDate::Day()]]
- [[cDate::Year()]]
- [[cDate::TimeStamp()]]
