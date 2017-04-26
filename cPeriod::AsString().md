Method AsString( )
-----
```
 public   string libdatephp\cPeriod::AsString(integer $representation)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod.md)

AsString() returns a string of the period of time in day.month.year notation.

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;AsString( );



#### Arguments
* $representation **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;how the output string should be formatted - defaults to self::Representation_DMY ( DMY
notation). Can be set to Representation_MDY or Representation_SQL, too&lt;/p&gt;



