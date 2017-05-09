Method AsISO8601( )
-----
```
 public   string libdatephp\cDate::AsISO8601()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsISO8601() returns the ISO representation of the date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsISO8601( );





#### Returns
    string the date string in ISO format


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
