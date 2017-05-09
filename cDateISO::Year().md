Method Year( )
-----
```
 public   integer libdatephp\cDate::Year()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

Year() returns the year part of the date

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );

     for ( $i = 0; $i &lt; 12; $i++ ) {
	$dt-&gt;GoFirstWeekOfMonthISO( );
	echo &quot;\n The first week of the month &quot; . $dt-&gt;Month( ) . &#039; in &#039; . $dt-&gt;Year( ) . &#039; starts on the &#039; . $dt-&gt;AsSQL( );
	echo &#039;. The month has &#039; . $dt-&gt;WeeksOfMonth( ) . &#039; calendar weeks &#039;;
	$dt-&gt;AddMonths( );
     }
```





#### Returns
    integer the year part


See also
----------


- [[cDate::Day()]]
- [[cDate::Day0()]]
- [[cDate::Month()]]
- [[cDate::Month0()]]
- [[cDate::TimeStamp()]]
- [[cDate::Year()]]
