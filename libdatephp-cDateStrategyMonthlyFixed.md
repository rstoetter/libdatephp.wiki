libdatephp\\cDateStrategyMonthlyFixed
-------


* Class name: cDateStrategyMonthlyFixed
* Namespace: libdatephp
* Parent class: array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)



cDateStrategy is an ABSTRACT base class and a framework for derived classes which calculate recurring events.

There are several child classes for specialized tasks:

- cDateStrategyDaily
- cDateStrategyDailyFixed
- cDateStrategyMonthly
- cDateStrategyMonthlyFixed
- cDateStrategyNoInterval
- cDateStrategySimpleDate
- cDateStrategySimpleInterval
- cDateStrategyWeekly

abstract methods are:

- IsValid( )
- GetFollower( )
- GetFirstDate( )
- FromString( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays


## constants of class cDateStrategyMonthlyFixed
----------



- [[cDateStrategyMonthlyFixed::DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthlyFixed::DIRECTION_FORWARD]] 

- [[cDateStrategyMonthlyFixed::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyMonthlyFixed::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthlyFixed::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyMonthlyFixed::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyMonthlyFixed
----------



-   static  [[cDateStrategyMonthlyFixed::$m_a_celebrities]]


-   [[cDateStrategyMonthlyFixed::$m_a_holidays]]


-   static  [[cDateStrategyMonthlyFixed::$m_debug]]



## methods of class cDateStrategyMonthlyFixed
-------


- [[cDateStrategyMonthlyFixed::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFriday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetFriday()
```
    

- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetLatestDayNumber()
```
    

- [[cDateStrategyMonthlyFixed::GetMonday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetMonday()
```
    

- [[cDateStrategyMonthlyFixed::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetOnFifth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFifth()
```
    

- [[cDateStrategyMonthlyFixed::GetOnFirst()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFirst()
```
    

- [[cDateStrategyMonthlyFixed::GetOnFourth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFourth()
```
    

- [[cDateStrategyMonthlyFixed::GetOnLast()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnLast()
```
    

- [[cDateStrategyMonthlyFixed::GetOnSecond()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnSecond()
```
    

- [[cDateStrategyMonthlyFixed::GetOnThird()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnThird()
```
    

- [[cDateStrategyMonthlyFixed::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetSaturday()
```
    

- [[cDateStrategyMonthlyFixed::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetSunday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetSunday()
```
    

- [[cDateStrategyMonthlyFixed::GetThursday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetThursday()
```
    

- [[cDateStrategyMonthlyFixed::GetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetTuesday()
```
    

- [[cDateStrategyMonthlyFixed::GetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetWednesday()
```
    

- [[cDateStrategyMonthlyFixed::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetWeekNumbers()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekNumbers()
```
    

- [[cDateStrategyMonthlyFixed::ResetWeekdays()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekdays()
```
    

- [[cDateStrategyMonthlyFixed::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetFriday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetFriday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetMonday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetMonday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnFifth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFifth($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnFirst()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFirst($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnFourth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFourth($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnLast()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnLast($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnSecond()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnSecond($set)
```
    

- [[cDateStrategyMonthlyFixed::SetOnThird()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnThird($set)
```
    

- [[cDateStrategyMonthlyFixed::SetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetSaturday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetSunday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetSunday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetThursday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetThursday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetTuesday($set)
```
    

- [[cDateStrategyMonthlyFixed::SetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetWednesday($set)
```
    

- [[cDateStrategyMonthlyFixed::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::cDateStrategyMonthlyFixed()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::cDateStrategyMonthlyFixed($str)
```
    

- [[cDateStrategyMonthlyFixed::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)

