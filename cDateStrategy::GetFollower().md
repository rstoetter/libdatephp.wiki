<<<<<<< HEAD
Method GetFollower( )
===============
 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()

* Namespace : libdatephp
* Class name: cDateStrategy
* This is an **abstract** method

The ABSTRACT method GetFollower( ) returns the next date after $obj_date, which fits to the specifications
Subclasses have to code this method before the class can be used





See also
----------


- [[cDateStrategy::IsValid()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::FromString()]]
=======
GetFollower(  $obj_date) : \libdatephp\cDate

The ABSTRACT method GetFollower( ) returns the next date after $obj_date, which fits to the specifications Subclasses have to code this method before the class can be used

Parameters

$obj_date cDate	the date where the calculation should start

## Returns

\libdatephp\cDate —
cDate object with the next fitting date or null, if no fitting date could be found ( overflow, underflow)
>>>>>>> 5cfa67080da6e3e78b002cd28358d7b6c89dddb8
