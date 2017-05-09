Method lt( )
-----
```
 public   boolean libdatephp\cDate::lt(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

lt() aka &quot;less than&quot; returns true, if the date is before the date $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;lt( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;


#### Returns
    boolean returns true, if the managed date comes before $cmp


See also
----------


- [[cDate::eq()]]
- [[cDate::ge()]]
- [[cDate::gt()]]
- [[cDate::le()]]
- [[cDate::lt()]]
