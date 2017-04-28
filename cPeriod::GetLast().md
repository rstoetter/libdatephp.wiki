Method GetLast( )
-----
```
 public   \libdatephp\cDate libdatephp\cPeriod::GetLast()
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

GetLast() returns the ending date of the period of time

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;GetLast( )-&gt;AsSQL( );





#### Returns
    \libdatephp\cDate a cDate value




