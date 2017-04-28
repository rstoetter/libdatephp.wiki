Method AsRFC2822( )
-----
```
 public   string libdatephp\cDate::AsRFC2822()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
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
