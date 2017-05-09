Method SetDate( )
-----
```
 public   mixed libdatephp\cDate::SetDate(mixed $m, integer $d, integer $y)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SetDate() sets the date

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SetDate( 4, 21, 2012 );



#### Arguments
* $m **mixed** - &lt;p&gt;the month [1..12] or a cDate variable&lt;/p&gt;
* $d **integer** - &lt;p&gt;the day [1..31]&lt;/p&gt;
* $y **integer** - &lt;p&gt;the year&lt;/p&gt;



See also
----------


- [[cDate::SetDate()]]
- [[cDate::SetToday()]]
