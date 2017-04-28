Method AsMDY( )
-----
```
 public   string libdatephp\cDate::AsMDY()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsMDY() returns the MDY (month, day, year) representation of the date without leading zeroes

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsMDY( );





#### Returns
    string the MDY string


See also
----------


- [[cDate::AsSQL()]]
- [[cDate::AsMDY()]]
- [[cDate::AsDMY()]]
- [[cDate::AsMDY0()]]
- [[cDate::AsDMY0()]]
- [[cDate::AsUTC()]]
- [[cDate::AsAMPM()]]
- [[cDate::As_ampm()]]
- [[cDate::AsSwatch()]]
- [[cDate::AsISO8601()]]
- [[cDate::AsRFC2822()]]
