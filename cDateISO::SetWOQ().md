Method SetWOQ( )
-----
```
 public   mixed libdatephp\cDate::SetWOQ(integer $w, integer $wd)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SetWOQ() sets the date to the monday of the $w-th week in the actual quarter and searches then the first day of week $wd

week numbers are one-based and start with 1. The first week in the year has the number 1

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
assert( $dt-&gt;WOM( ) == 1 );
echo &quot;\n wom = &quot; . $dt-&gt;WOM();
$dt-&gt;GoWOM( 5 );
assert( $dt-&gt;WOM( ) == 5 );
$dt = new \libdatephp\cDate( 1, 1, 2017 );
$dt-&gt;GoWOM( 5, \libdatephp\cDate::DOW_THURSDAY );
assert( $dt-&gt;IsThursday( ) );
assert( $dt-&gt;eq( new \libdatephp\cDate( 2,2,2017) ) );
```



#### Arguments
* $w **integer** - &lt;p&gt;the week number to set in the actual quarter&lt;/p&gt;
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
