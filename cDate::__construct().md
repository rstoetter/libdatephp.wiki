__construct(mixed  $m = -1, mixed  $d = -1, integer  $y = -1) : \libdatephp\cDate

The constructor for the cDate class

## Example:

$p = new cDate( 11, 22, 2016, 11, 23, 2016 ); from month, day, year

$p = new cDate( ); a date with today's date

$dtm = new cPeriod( new cDate( 11, 22, 2016 ) ); a copy constructor

$dtm = new cPeriod( 20516 ); from a timestamp

## Parameters

mixed	$m	
can be an int as month or a timestamp or a cDate

mixed	$d	
can be a date or an int as day or a cDate

integer	$y	
the year of the first date

## Returns

\libdatephp\cDate