Method AsUTC( )
-----
```
 public   string libdatephp\cDate::AsUTC()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsUTC() returns the UTC representation of the date - with an offset of the timezone in seconds

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsUTC( );





#### Returns
    string the date string with the UTC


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
