Method AsMDY( )
-----
```
 public   string libdatephp\cDate::AsMDY()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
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


- [[cDate::AsAMPM()]]
- [[cDate::AsDMY()]]
- [[cDate::AsDMY0()]]
- [[cDate::AsISO8601()]]
- [[cDate::AsMDY()]]
- [[cDate::AsMDY0()]]
- [[cDate::AsRFC2822()]]
- [[cDate::AsSQL()]]
- [[cDate::AsSwatch()]]
- [[cDate::AsUTC()]]
- [[cDate::As_ampm()]]
