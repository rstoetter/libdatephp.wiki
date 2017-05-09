libdatephp\\cDateStrategyMonthly
-------


* Class name: cDateStrategyMonthly
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyMonthly calculates recurring monthly events based on daynumber(s) or monthnumber(s). It is specialized to find one or some events
in the months, which are examined. Certain events in certain months. For example it can solve the problem to find
matching events for the fith and seventh day of a month in the months april and december.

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
- GetFirstDate( )
- FromString( )
- GetNextEventSlot( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays


## constants of class cDateStrategyMonthly
----------



- [[cDateStrategyMonthly::DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthly::DIRECTION_FORWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyMonthly
----------



-   static  [[cDateStrategyMonthly::$m_a_celebrities]]


-   [[cDateStrategyMonthly::$m_a_holidays]]


-   [[cDateStrategyMonthly::$m_debug]]



## methods of class cDateStrategyMonthly
-------


- [[cDateStrategyMonthly::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::AddMonth()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::AddMonth(integer $n)
```
    

- [[cDateStrategyMonthly::AddMonthDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::AddMonthDay(integer $n)
```
    

- [[cDateStrategyMonthly::AdjustedUnderOverflow()]]
```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::CalculateExceptions()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::CalculateExceptions($year)
```
    

- [[cDateStrategyMonthly::Dump()]]
```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ExistsMonth()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::ExistsMonth(integer $n)
```
    

- [[cDateStrategyMonthly::ExistsMonthDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::ExistsMonthDay(integer $n)
```
    

- [[cDateStrategyMonthly::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetFollower()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetFullMonthArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::GetFullMonthArray(array $ary)
```
    

- [[cDateStrategyMonthly::GetFullMonthDayArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::GetFullMonthDayArray(array $ary)
```
    

- [[cDateStrategyMonthly::GetMonthArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::GetMonthArray(array $ary)
```
    

- [[cDateStrategyMonthly::GetMonthDayArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::GetMonthDayArray(array $ary)
```
    

- [[cDateStrategyMonthly::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetNextEventSlot()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::RemoveMonth()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::RemoveMonth(integer $n)
```
    

- [[cDateStrategyMonthly::RemoveMonthDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::RemoveMonthDay(integer $n)
```
    

- [[cDateStrategyMonthly::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ResetMonthDays()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::ResetMonthDays()
```
    

- [[cDateStrategyMonthly::ResetMonths()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::ResetMonths()
```
    

- [[cDateStrategyMonthly::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

