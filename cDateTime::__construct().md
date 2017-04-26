Method __construct( )
-----
```
 public   \libdatephp\cDateTime libdatephp\cDateTime::__construct()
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






