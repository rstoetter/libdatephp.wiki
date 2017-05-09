Method FromAnyString( )
-----
```
 public   mixed libdatephp\cDate::FromAnyString(string $str)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

The method FromAnyString( ) sets the internal date according to the string $str. It recognizes the input format
( MDY, SQL, DMY ) automatically.

Example:

```
$dt = new \libdatephp\cDate( 1, 1, 2017 );
for ( $i = 0; $i &lt; 12; $i++ ) {
     echo &quot;\n the month &quot; . $dt-&gt;C_Month_Long_EN( ) . &#039; of the year &#039; . $dt-&gt;Year( ) . &#039; has &#039; . $dt-&gt;WeeksOfMonth( ) . &#039; weeks&#039;;
     $dt-&gt;AddMonths( );
}
```



#### Arguments
* $str **string** - &lt;p&gt;the string with the date&lt;/p&gt;



See also
----------


- [[cDate::FromDMY()]]
- [[cDate::FromMDY()]]
- [[cDate::FromSQL()]]
