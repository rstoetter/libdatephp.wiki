Method AsDMY0( )
-----
```
 public   string libdatephp\cDate::AsDMY0()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsDMY0() returns the DMY (day, month, year) representation of the date with leading zeroes

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsDMY( );





#### Returns
    string the DMY string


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
