Method GoWOM( )
-----
```
 public   mixed libdatephp\cDateISO::GoWOM(integer $w, integer $wd)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

GoWOM() sets the date to the monday of the $w-th week in the actual month and searches then the first day of week $wd

week numbers are one-based and start with 1. The first week in the year has the number 1

If it is the first or last week of a month or year, then you often will encounter split weeks, where some weekdays are missing.
In this case GoWOM( ) positions on the monday of this week and will not move into the next month or year. It will output a warning message, too.
You can check for split weeks before with MaxWeekday( ).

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
* $w **integer** - &lt;p&gt;the week number to set&lt;/p&gt;
* $wd **integer** - &lt;p&gt;the day of week to search. Defaults to DOW_MONDAY&lt;/p&gt;



See also
----------


- [[cDateISO::GoWOM()]]
- [[cDateISO::MaxWeekday()]]
- [[cDateISO::SetDay()]]
- [[cDateISO::SetMonth()]]
- [[cDateISO::SetTimeStamp()]]
- [[cDateISO::SetWOQ()]]
- [[cDateISO::SetWOY()]]
- [[cDateISO::SetYear()]]
