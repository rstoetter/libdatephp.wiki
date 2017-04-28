Method AsString( )
-----
```
 public   string libdatephp\cPeriod::AsString(integer $representation)
```
* Namespace : libdatephp
* Class name: [cPeriod](libdatephp-cPeriod)
* This method is defined by [libdatephp\cPeriod](libdatephp-cPeriod)

AsString() returns a string of the period of time in day.month.year notation.

Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p-&gt;AsString( );



#### Arguments
* $representation **integer** - &lt;p&gt;how the output string should be formatted - defaults to self::Representation_DMY ( DMY
notation). Can be set to Representation_MDY or Representation_SQL, too&lt;/p&gt;


#### Returns
    string a string with the dates of the period of time




