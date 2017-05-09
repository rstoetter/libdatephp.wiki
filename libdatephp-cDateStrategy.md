libdatephp\\cDateStrategy
-------


* Class name: cDateStrategy
* Namespace: libdatephp
* This is an **abstract** class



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


## constants of class cDateStrategy
----------



- [[cDateStrategy::DIRECTION_BACKWARD]] 

- [[cDateStrategy::DIRECTION_FORWARD]] 

- [[cDateStrategy::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategy::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategy::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategy::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategy
----------



-   static  [[cDateStrategy::$m_a_celebrities]]


-   [[cDateStrategy::$m_a_holidays]]


-   [[cDateStrategy::$m_debug]]



## methods of class cDateStrategy
-------


- [[cDateStrategy::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    

- [[cDateStrategy::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    

- [[cDateStrategy::AdjustedUnderOverflow()]]
```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
    

- [[cDateStrategy::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    

- [[cDateStrategy::Dump()]]
```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```
    

- [[cDateStrategy::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    

- [[cDateStrategy::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    

- [[cDateStrategy::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    

- [[cDateStrategy::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    

- [[cDateStrategy::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    

- [[cDateStrategy::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    

- [[cDateStrategy::GetFollower()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
    

- [[cDateStrategy::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    

- [[cDateStrategy::GetNextEventSlot()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
    

- [[cDateStrategy::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    

- [[cDateStrategy::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    

- [[cDateStrategy::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    

- [[cDateStrategy::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    

- [[cDateStrategy::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    

- [[cDateStrategy::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    

- [[cDateStrategy::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    

- [[cDateStrategy::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    

- [[cDateStrategy::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    

- [[cDateStrategy::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    

- [[cDateStrategy::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    

- [[cDateStrategy::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    

- [[cDateStrategy::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    

- [[cDateStrategy::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    

- [[cDateStrategy::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    

- [[cDateStrategy::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    

- [[cDateStrategy::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    

- [[cDateStrategy::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```
    

- [[cDateStrategy::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```
    

- [[cDateStrategy::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```
    

- [[cDateStrategy::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    

- [[cDateStrategy::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    

- [[cDateStrategy::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    

- [[cDateStrategy::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    

- [[cDateStrategy::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    

- [[cDateStrategy::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    
