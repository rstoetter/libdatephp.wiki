Method SetWOY( )
-----
```
 public   mixed libdatephp\cDate::SetWOY(integer $w, integer $wd)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SetWOY() sets the date to the monday of the $w-th week in the year and searches then the first day of week $wd

week numbers are one-based and start with 1. The first week in the year has the number 1

Example:

use libdatephp;

$dt = new cDate( 11, 23, 2016 );

$dt-&gt;SetWOY( 24 );

Example:
```
$dt = new \libdatephp\cDate( 4, 28, 2017 );
$dt-&gt;SetWOY( 1 );
assert( $dt-&gt;WOY( ) == 1 );
assert( $dt -&gt; eq( new \libdatephp\cDate( 1,2,2017) ) );
$dt-&gt;SetWOY( 18 );
assert( $dt-&gt;WOY( ) == 18 );
assert( $dt -&gt; eq( new \libdatephp\cDate( 5,1,2017) ) );
$dt-&gt;SetWOY( 19, \libdatephp\cDate::DOW_THURSDAY );
assert( $dt-&gt;IsThursday( ) );
assert( $dt-&gt;eq( new \libdatephp\cDate( 5,11,2017) ) );
```



#### Arguments
* $w **integer** - &lt;p&gt;the week number to set&lt;/p&gt;
* $wd **integer** - &lt;p&gt;the day of week to search. Defaults to DOW_MONDAY&lt;/p&gt;



See also
----------


- [[cDate::SetDay()]]
- [[cDate::SetMonth()]]
- [[cDate::SetTimeStamp()]]
- [[cDate::SetWOQ()]]
- [[cDate::SetWOY()]]
- [[cDate::SetYear()]]
- [[cDateISOGoWOM()]]
