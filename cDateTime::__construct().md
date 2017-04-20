__construct(mixed  $p1, integer  $p2, integer  $p3, integer  $p4, integer  $p5, integer  $p6) : \libdatephp\cDateTime

constructor for the cDateTime class

$dtm = new cDateTime( 11, 22, 2016, 5, 0, 0 ); from month, day, year, hours, minutes, seconds

$dtm = new cDateTime( '11-22-2016 5:0:0' ); from string

$dtm = new cDateTime( new cDate( 11, 22, 2016 ) ); from cDate

$dtm = new cDateTime( 20516 ); from a timestamp.

## Parameters

mixed	$p1	
can be an int as year or a timestamp, a cDateTime or a cDate or a string

integer	$p2	
the day or 0

integer	$p3	
the year or 0

integer	$p4	
the hour or 0

integer	$p5	
the minute or 0

integer	$p6	
the second or 0

## Returns

\libdatephp\cDateTime