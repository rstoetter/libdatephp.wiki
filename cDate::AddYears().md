Method AddYears( )
-----
```
 public   mixed libdatephp\cDate::AddYears()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

AddYears() adds / subtracts $diff years to / from the managed date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;AddYears( - 2 )-&gt;AsSQL( );






