ForEachWeekday(  $func) 

ForEachDate() execute the function $func on each weekday in the managed period of time

## Example:

use libdatephp;

function myfunc( $dt ) { echo "\n" . $dt->AsSQL( ); }

$p1 = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) ); $func = "myfunc"; $p1->ForEachDate( $func );

## Parameters

$func	
string the function pointer