Method le( )
-----
```
 public   boolean libdatephp\cDate::le(mixed $cmp)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

le() aka &quot;lesser equal&quot; returns true, if the date is the same as $cmp or comes before $cmp

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;le( cDate( ) ) ) do_someting( );



#### Arguments
* $cmp **mixed** - &lt;p&gt;timestamp or cDate&lt;/p&gt;


#### Returns
    boolean returns true, if the managed date is the same as $cmp or comes before $cmp


See also
----------


- [[cDate::eq()]]
- [[cDate::ge()]]
- [[cDate::gt()]]
- [[cDate::le()]]
- [[cDate::lt()]]
