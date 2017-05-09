libdatephp\\cDateStrategySimpleDate
-------


* Class name: cDateStrategySimpleDate
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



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
- GetFirstDate( )
- FromString( )
- GetNextEventSlot( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays


## constants of class cDateStrategySimpleDate
----------



- [[cDateStrategySimpleDate::DIRECTION_BACKWARD]] 

- [[cDateStrategySimpleDate::DIRECTION_FORWARD]] 

- [[cDateStrategySimpleDate::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategySimpleDate::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategySimpleDate::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategySimpleDate::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategySimpleDate
----------



-   static  [[cDateStrategySimpleDate::$m_a_celebrities]]


-   [[cDateStrategySimpleDate::$m_a_holidays]]


-   [[cDateStrategySimpleDate::$m_debug]]



## methods of class cDateStrategySimpleDate
-------


- [[cDateStrategySimpleDate::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::AdjustedUnderOverflow()]]
```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::Dump()]]
```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetDate()]]
```
     public  mixed libdatephp\cDateStrategySimpleDate::GetDate()
```
    

- [[cDateStrategySimpleDate::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetFollower()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetNextEventSlot()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetPrevTerminDate()]]
```
     public  mixed libdatephp\cDateStrategySimpleDate::GetPrevTerminDate($datestart, $dateisfirst)
```
    

- [[cDateStrategySimpleDate::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetDate()]]
```
     public  mixed libdatephp\cDateStrategySimpleDate::SetDate($dateObj)
```
    

- [[cDateStrategySimpleDate::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleDate::cDateStrategySimpleDate()]]
```
     public  mixed libdatephp\cDateStrategySimpleDate::cDateStrategySimpleDate($str)
```
    
