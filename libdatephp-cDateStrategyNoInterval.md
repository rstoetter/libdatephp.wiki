libdatephp\\cDateStrategyNoInterval
-------


* Class name: cDateStrategyNoInterval
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyNoInterval is a container for date objects, which follow no special pattern. The dates cannot move forward or backward.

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


## constants of class cDateStrategyNoInterval
----------



- [[cDateStrategyNoInterval::DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyNoInterval
----------



-   static  [[cDateStrategyNoInterval::$m_a_celebrities]]


-   [[cDateStrategyNoInterval::$m_a_holidays]]


-   [[cDateStrategyNoInterval::$m_debug]]



## methods of class cDateStrategyNoInterval
-------


- [[cDateStrategyNoInterval::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::AddDate()]]
```
     public  boolean libdatephp\cDateStrategyNoInterval::AddDate(\libdatephp\cDate $date_obj)
```
    

- [[cDateStrategyNoInterval::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::AdjustedUnderOverflow()]]
```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::ContainsDate()]]
```
     public  boolean libdatephp\cDateStrategyNoInterval::ContainsDate(\libdatephp\cDate $dt)
```
    

- [[cDateStrategyNoInterval::Dump()]]
```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetFollower()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetNextDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategyNoInterval::GetNextDate(\libdatephp\cDate $date_start, boolean $date_is_first)
```
    

- [[cDateStrategyNoInterval::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetNextEventSlot()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::IsDate()]]
```
     public  boolean libdatephp\cDateStrategyNoInterval::IsDate(\libdatephp\cDate $date_obj)
```
    

- [[cDateStrategyNoInterval::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyNoInterval::__cmp_dates()]]
```
     public  static  mixed libdatephp\cDateStrategyNoInterval::__cmp_dates($d1, $d2)
```
    

- [[cDateStrategyNoInterval::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

