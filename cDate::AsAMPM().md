Method AsAMPM( )
-----
```
 public   string libdatephp\cDate::AsAMPM()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsAMPM() returns the representation of the date - with AM (ante meridiem) / PM (post meridiem) in uppercase

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;AsAMPM( );





#### Returns
    string the date string with AM/PM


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
