<<<<<<< HEAD
Method GetNextEventDate( )
===============
 public   \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()

* Namespace : libdatephp
* Class name: cDateStrategy

The method GetNextEventDate( ) returns a cDate, if





See also
----------


- [[cDateStrategy::GetNextEventDate()]]
- [[cDateStrategy::IsEventDate()]]
=======
GetNextEventDate(  $obj_date_start,   $is_first_date = true) : \libdatephp\cDate|null

The method GetNextEventDate( ) returns a cDate, if

## Parameters

$obj_date_start	
cDate The date, from which the calculation should start

$is_first_date	
bool true, if $obj_date_start is the first one out of a series. If it is true, and the starting date of the managed period of time is the same as $obj_date_start, the the starting date will be returned by the method. $is_first_date defaults to true

## Returns

\libdatephp\cDate|null —
returns a cDate, if a matching follower could be found or null, if not
>>>>>>> 5cfa67080da6e3e78b002cd28358d7b6c89dddb8
