Method __construct( )
-----
```
 public   \libdatephp\cDate libdatephp\cDate::__construct()
```
* Namespace : libdatephp
* Class name: [cDate](libdatephp-cDate.md)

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






