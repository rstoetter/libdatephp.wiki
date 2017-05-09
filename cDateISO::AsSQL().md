Method AsSQL( )
-----
```
 public   string libdatephp\cDate::AsSQL()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

AsSQL() returns the SQL representation of the date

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
    string the SQL string


See also
----------


- [[cDate::AsAMPM()]]
- [[cDate::AsDMY()]]
- [[cDate::AsDMY0()]]
- [[cDate::AsISO8601()]]
- [[cDate::AsMDY()]]
- [[cDate::AsMDY0()]]
- [[cDate::AsRFC2822()]]
- [[cDate::AsSQL()]]
- [[cDate::AsSwatch()]]
- [[cDate::AsUTC()]]
- [[cDate::As_ampm()]]
