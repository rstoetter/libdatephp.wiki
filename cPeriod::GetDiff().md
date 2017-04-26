Method GetDiff( )
-----
```
 public   integer libdatephp\cPeriod::GetDiff()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

GetDiff() returns the difference between the starting and the ending date
The function returns 0, if both dates have the same date

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetDiff( );




See also
----------


- [[cPeriod::GetLen()]]
