Method GetLen( )
-----
```
 public   integer libdatephp\cPeriod::GetLen()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

GetLen() returns the days between the starting and the ending date
The function returns 1, if both dates have the same date

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetLen( );




See also
----------


- [[cPeriod::GetDiff()]]
