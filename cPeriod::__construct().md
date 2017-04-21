__construct(mixed  $a = -1, mixed  $b = -1, integer  $c = -1, integer  $d = -1, integer  $e = -1, integer  $f = -1) : \libdatephp\cPeriod

The constructor for the cPeriod class

## Example

$p = new cPeriod( 11, 22, 2016, 11, 23, 2016 ); from month, day, year, month, day, year

$p = new cPeriod( ); a period with today as start and length one day

$dtm = new cPeriod( new cDate( 11, 22, 2016 ) ); one day long period with the date as starting date

$dtm = new cPeriod( new cDate( 11, 22, 2016 ), 20 ); 20 days from the date as starting date

$dtm = new cPeriod( 20516, 30517 ); from two timestamps

$dtm = new cPeriod( new cDate( 11, 22, 2016 ), new cDate( 11, 25, 2016 ) ); from two dates

$dtm = new cPeriod( 11, 23, 2016 ); from a date

$dtm = new cPeriod( 11, 23, 2016, 20 ); 20 days from a date

## Parameters

mixed	$a	
can be an int as month or a timestamp or a cDate

mixed	$b	
can be a date or an int as day or a cDate

integer	$c	
the year of the first date

integer	$d	
the month of the ending date

integer	$e	
the day of the ending date

integer	$f	
the year of the ending date

## Returns

\libdatephp\cPeriod