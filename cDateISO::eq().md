Method eq( )
-----
```
 public   boolean libdatephp\cDate::eq(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

eq() aka &quot;equals&quot; returns true, if the date is the same as the date in the parameter

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;eq( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;


#### Returns
    boolean returns true, if both dates are equal


See also
----------


- [[cDate::eq()]]
- [[cDate::ge()]]
- [[cDate::gt()]]
- [[cDate::le()]]
- [[cDate::lt()]]
