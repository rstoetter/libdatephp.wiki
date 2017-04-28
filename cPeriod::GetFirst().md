Method GetFirst( )
-----
```
 public   \libdatephp\cDate libdatephp\cPeriod::GetFirst()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GetFirst() returns the starting date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetFirst( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate a cDate value




