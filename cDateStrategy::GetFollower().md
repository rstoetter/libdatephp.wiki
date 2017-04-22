GetFollower(  $obj_date) : \libdatephp\cDate

The ABSTRACT method GetFollower( ) returns the next date after $obj_date, which fits to the specifications Subclasses have to code this method before the class can be used

Parameters

$obj_date cDate	the date where the calculation should start

## Returns

\libdatephp\cDate —
cDate object with the next fitting date or null, if no fitting date could be found ( overflow, IsUnderflow)