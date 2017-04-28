Method IsDST( )
-----
```
 public   boolean libdatephp\cDate::IsDST()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsDST() returns true, if the date is in DST  Same as IsSommerzeit( ).

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

if ( $dt-&gt;IsDST( ) ) do_someting( );





#### Returns
    boolean true if the date is in DST


See also
----------


- [[cDate::IsSommerzeit()]]
- [[cDate::IsDST()]]
