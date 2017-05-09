Method IsSommerzeit( )
-----
```
 public   boolean libdatephp\cDate::IsSommerzeit()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsSommerzeit() returns true, if the date is in DST  Same as IsDST( ).

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsSommerzeit( ) ) do_someting( );





#### Returns
    boolean true if the date is in DST


See also
----------


- [[cDate::IsDST()]]
- [[cDate::IsSommerzeit()]]
