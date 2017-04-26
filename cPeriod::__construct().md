Method __construct( )
-----
```
 public   \libdatephp\cPeriod libdatephp\cPeriod::__construct(mixed $a, mixed $b, integer $c, integer $d, integer $e, integer $f)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

The constructor for the cPeriod class

$p = new cPeriod( 11, 22, 2016, 11, 23, 2016 );
 from month, day, year, month, day, year

 $p = new cPeriod(  );
 a period with today as start and length one day

 $dtm = new cPeriod( new cDate( 11, 22, 2016 ) );
 one day long period with the date as starting date


 $dtm = new cPeriod( new cDate( 11, 22, 2016 ), 20 );
 20 days from the date as starting date

 $dtm = new cPeriod( 20516, 30517 );
 from two timestamps

 $dtm = new cPeriod( new cDate( 11, 22, 2016 ), new cDate( 11, 25, 2016 ) );
 from two dates

 $dtm = new cPeriod( 11, 23, 2016 );
 from a date

 $dtm = new cPeriod( 11, 23, 2016, 20 );
 20 days from a date



#### Arguments
* $a **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;can be an int as month or a timestamp or a cDate&lt;/p&gt;
* $b **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;can be a date or an int as day or a cDate&lt;/p&gt;
* $c **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the year of the first date&lt;/p&gt;
* $d **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the month of the ending date&lt;/p&gt;
* $e **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the day of the ending date&lt;/p&gt;
* $f **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the year of the ending date&lt;/p&gt;



