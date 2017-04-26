libdatephp\\cDateStrategyDailyFixed
-------


* Class name: cDateStrategyDailyFixed
* Namespace: libdatephp
* Parent class: array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyDaily calculates recurring daily events. It is specialized to find simgle events in a specific period of time (month, quarter, year).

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


## constants of class cDateStrategyDailyFixed
----------



- [[cDateStrategyDailyFixed::DIRECTION_BACKWARD]] 

- [[cDateStrategyDailyFixed::DIRECTION_FORWARD]] 

- [[cDateStrategyDailyFixed::FIX_DAY_MONTH]] 

- [[cDateStrategyDailyFixed::FIX_DAY_QUARTER]] 

- [[cDateStrategyDailyFixed::FIX_DAY_YEAR]] 

- [[cDateStrategyDailyFixed::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyDailyFixed::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyDailyFixed::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyDailyFixed::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyDailyFixed
----------



-   static  [[cDateStrategyDailyFixed::$m_a_celebrities]]


-   [[cDateStrategyDailyFixed::$m_a_holidays]]


-   static  [[cDateStrategyDailyFixed::$m_debug]]



## methods of class cDateStrategyDailyFixed
-------


- [[cDateStrategyDailyFixed::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetDayNumber()]]
```
     public  integer libdatephp\cDateStrategyDailyFixed::GetDayNumber()
```
    

- [[cDateStrategyDailyFixed::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetPeriodType()]]
```
     public  integer libdatephp\cDateStrategyDailyFixed::GetPeriodType()
```
    

- [[cDateStrategyDailyFixed::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::ScheduleLazy()]]
```
     private  void libdatephp\cDateStrategyDailyFixed::ScheduleLazy()
```
    

- [[cDateStrategyDailyFixed::SetDayNumber()]]
```
     public  mixed libdatephp\cDateStrategyDailyFixed::SetDayNumber(integer $set)
```
    

- [[cDateStrategyDailyFixed::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetPeriodType()]]
```
     public  mixed libdatephp\cDateStrategyDailyFixed::SetPeriodType(integer $set)
```
    

- [[cDateStrategyDailyFixed::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyDailyFixed::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)

