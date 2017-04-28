Method GetDiff( )
-----
```
 public   integer libdatephp\cPeriod::GetDiff()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GetDiff() returns the difference between the starting and the ending date
The function returns 0, if both dates have the same date

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetDiff( );





#### Returns
    integer the difference of the period of time in days


See also
----------


- [[cPeriod::GetLen()]]
