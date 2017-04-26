Method __construct( )
-----
```
 public   \libdatephp\cDateTime libdatephp\cDateTime::__construct(mixed $p1, integer $p2, integer $p3, integer $p4, integer $p5, integer $p6)
```
* Namespace : libdatephp
* Class name: [cDateTime](libdatephp-cDateTime.md)

constructor for the cDateTime class

$dtm = new cDateTime( 11, 22, 2016, 5, 0, 0 );
 from month, day, year, hours, minutes, seconds

 $dtm = new cDateTime( &#039;11-22-2016 5:0:0&#039; );
 from string

 $dtm = new cDateTime( new cDate( 11, 22, 2016 ) );
 from cDate


 $dtm = new cDateTime( 20516 );
 from a timestamp.



#### Arguments
* $p1 **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;can be an int as year or a timestamp, a cDateTime or a cDate or a string&lt;/p&gt;
* $p2 **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the day or 0&lt;/p&gt;
* $p3 **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the year or 0&lt;/p&gt;
* $p4 **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the hour or 0&lt;/p&gt;
* $p5 **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the minute or 0&lt;/p&gt;
* $p6 **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;the second or 0&lt;/p&gt;



