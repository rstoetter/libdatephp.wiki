Method Month( )
-----
```
 public   integer libdatephp\cDate::Month()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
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


- [[cDate::Day()]]
- [[cDate::Day0()]]
- [[cDate::Month()]]
- [[cDate::Month0()]]
- [[cDate::TimeStamp()]]
- [[cDate::Year()]]
