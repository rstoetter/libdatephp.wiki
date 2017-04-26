Method As_ampm( )
-----
```
 public   string libdatephp\cDate::As_ampm()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)

As_AMPM() returns the representation of the date - with AM (ante meridiem) / PM (post meridiem) in lowercase

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

echo $dt-&gt;As_ampm( );





#### Returns
    string the date string with am/pm




