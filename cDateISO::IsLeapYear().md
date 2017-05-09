Method IsLeapYear( )
-----
```
 public   boolean libdatephp\cDate::IsLeapYear()
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

IsLeapYear() returns true, if the date is a leap year.

Example:
```
$dt = new \libdatephp\cDate( 1, 1, 2014 );
     for ( $i = 0; $i &lt; 50; $i++ ) {
	if ( $dt-&gt;IsLeapYear( ) ) {
	    echo &quot;\n &quot; . $dt-&gt;Year( ) . &#039; is a leapyear&#039;;
	}
	$dt-&gt;AddYears( );

     }
```





#### Returns
    boolean true if the date is a leap year




