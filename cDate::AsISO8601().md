Method AsISO8601( )
-----
```
 public   string libdatephp\cDate::AsISO8601()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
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
