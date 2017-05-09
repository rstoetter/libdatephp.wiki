Method AsRFC2822( )
-----
```
 public   string libdatephp\cDate::AsRFC2822()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsRFC2822() returns the RFC representation of the date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsRFC2822( );





#### Returns
    string the date string with am/pm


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
