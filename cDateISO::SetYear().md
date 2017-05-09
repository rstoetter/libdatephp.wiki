Method SetYear( )
-----
```
 public   mixed libdatephp\cDate::SetYear(integer $y)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

SetYear() sets the year part of the date

Example:

```
     $dt = new \libdatephp\cDate( 1, 1, 2014 );
     for ( $i = 2013; $i &lt; 2021; $i++ ) {
	$dt-&gt;SetYear( $i );
	$woy = $dt-&gt;WeeksOfYear( );
	$dt = $dt-&gt;FirstWeekOfYearISO( );
	echo &quot;\n The first week of the ISO year &quot; . $i . &#039; starts on the &#039; . $dt-&gt;AsSQL( );
	echo &#039;. The year has &#039; . $woy . &#039; calendar weeks &#039;;
}
```



#### Arguments
* $y **integer** - &lt;p&gt;the year part&lt;/p&gt;



See also
----------


- [[cDate::SetDay()]]
- [[cDate::SetMonth()]]
- [[cDate::SetTimeStamp()]]
- [[cDate::SetYear()]]
