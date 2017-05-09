Method __construct( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::__construct(mixed $m, mixed $d, integer $y)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDate](libdatephp-cDate)

The constructor for the cDate class

Example:

 $p = new cDate( 11, 22, 2016, 11, 23, 2016 );
 from month, day, year

 $p = new cDate( &#039;2017-02-28&#039; );
 from SQL string

 $p = new cDate( &#039;28.02.2017&#039; );
 from DMY string

 $p = new cDate( &#039;02-28-2017&#039; );
 from MDY string

 $p = new cDate(  );
 a date with today&#039;s date

 $dtm = new cDate( new cDate( 11, 22, 2016 ) );
 a copy constructor


 $dtm = new cPeriod( 20516 );
 from a timestamp



#### Arguments
* $m **mixed** - &lt;p&gt;can be an int as month or a timestamp or a cDate&lt;/p&gt;
* $d **mixed** - &lt;p&gt;can be a date or an int as day or a cDate&lt;/p&gt;
* $y **integer** - &lt;p&gt;the year of the first date&lt;/p&gt;


#### Returns
    \libdatephp\cDate 




