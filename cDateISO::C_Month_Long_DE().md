Method C_Month_Long_DE( )
-----
```
 public   string libdatephp\cDate::C_Month_Long_DE()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

C_Month_Long_DE() returns the German long string representation of the name of the month

Example:
```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
for ( $i = 0; $i &lt; 12; $i++ ) {
     echo &quot;\n the month &quot; . $dt-&gt;C_Month_Short_DE( ) . &#039; of the year &#039; . $dt-&gt;Year( ) . &#039; has &#039; . $dt-&gt;WeeksOfMonth( ) . &#039; weeks&#039;;
     $dt-&gt;AddMonths( );
}
```





#### Returns
    string the German long representation of the month of the date


See also
----------


- [[cDate::C_Month_Long_DE()]]
- [[cDate::C_Month_Long_EN()]]
- [[cDate::C_Month_Short_DE()]]
- [[cDate::C_Month_Short_EN()]]
- [[cDate::C_Weekday_Long_DE()]]
- [[cDate::C_Weekday_Long_EN()]]
- [[cDate::C_Weekday_Short_DE()]]
- [[cDate::C_Weekday_Short_EN()]]
