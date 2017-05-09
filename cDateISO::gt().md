Method gt( )
-----
```
 public   boolean libdatephp\cDate::gt(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

gt() aka &quot;greater than&quot; returns true, if the date is after $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;gt( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;


#### Returns
    boolean returns true, if the managed date comes after $cmp


See also
----------


- [[cDate::eq()]]
- [[cDate::ge()]]
- [[cDate::gt()]]
- [[cDate::le()]]
- [[cDate::lt()]]
