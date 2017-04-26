Method GetArray( )
-----
```
 public   void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval.md)

The method GetArray( ) returns a series of fitting dates between $obj_date_start and $obj_date_end or
a bunch of first occurences in the given direction $direction. The resulting dates are added to the array $ary





#### Arguments
* $ary **array(1) {
  [0] =>
  string(5) "array"
}
array** - &lt;p&gt;is the resulting array.&lt;/p&gt;
* $obj_date_start **array(1) {
  [0] =>
  string(36) "[libdatephp\cDate](libdatephp-cDate)"
}
[libdatephp\cDate](libdatephp-cDate)** - &lt;p&gt;is the date, where we start from.&lt;/p&gt;
* $obj_date_end **array(1) {
  [0] =>
  string(5) "mixed"
}
mixed** - &lt;p&gt;is the date, where we stop to calculate new events. If it is an int then it
defines the number of occurences to calculate from $obj_date_start on in direction $direction.&lt;/p&gt;
* $direction **array(1) {
  [0] =>
  string(7) "integer"
}
integer** - &lt;p&gt;is the direction on the time line, in which the events are calculated. It defaults to
DIRECTION_FORWARD.&lt;/p&gt;
* $debug **array(1) {
  [0] =>
  string(7) "boolean"
}
boolean** - &lt;p&gt;toggles the debugging mode on, if it is true. By default it is false.&lt;/p&gt;

See also
----------


- [[cDateStrategy::GetFirstDate()]]
- [[cDateStrategy::GetPredecessor()]]
- [[cDateStrategy::GetFollower()]]
- [[cDateStrategy::GetArray()]]
