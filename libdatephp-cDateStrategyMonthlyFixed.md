libdatephp\\cDateStrategyMonthlyFixed
-------


* Class name: cDateStrategyMonthlyFixed
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyMonthlyFixed calculates recurring monthly events based on weeknumber(s) or day(s) of week base. It is specialized to find one or some events
in the weeks, which are part of a certain week number or when the date falls onto a special day number . Certain events in certain weeks. For example it can solve
the problem to find matching events for the second thursday and friday in a month.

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


-   [[cDateStrategyMonthlyFixed::$m_debug]]



## methods of class cDateStrategyMonthlyFixed
-------


- [[cDateStrategyMonthlyFixed::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::AddWeek()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::AddWeek(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::AddWeekDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::AddWeekDay(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::AdjustedUnderOverflow()]]
```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::Dump()]]
```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ExistsWeek()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ExistsWeek(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::ExistsWeekDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ExistsWeekDay(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFollower()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetFullWeekArray(array $ary)
```
    

- [[cDateStrategyMonthlyFixed::GetFullWeekDayArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetFullWeekDayArray(array $ary)
```
    

- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
```
     public  integer libdatephp\cDateStrategyMonthlyFixed::GetLatestDayNumber()
```
    

- [[cDateStrategyMonthlyFixed::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetNextEventSlot()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::GetWeekArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetWeekArray(array $ary)
```
    

- [[cDateStrategyMonthlyFixed::GetWeekDayArray()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetWeekDayArray(array $ary)
```
    

- [[cDateStrategyMonthlyFixed::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::OnAnyWeek()]]
```
     public  boolean libdatephp\cDateStrategyMonthlyFixed::OnAnyWeek()
```
    

- [[cDateStrategyMonthlyFixed::OnLastWeek()]]
```
     public  boolean libdatephp\cDateStrategyMonthlyFixed::OnLastWeek()
```
    

- [[cDateStrategyMonthlyFixed::RemoveWeek()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::RemoveWeek(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::RemoveWeekDay()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::RemoveWeekDay(integer $n)
```
    

- [[cDateStrategyMonthlyFixed::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::ResetWeekDays()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekDays()
```
    

- [[cDateStrategyMonthlyFixed::ResetWeekNumbers()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekNumbers()
```
    

- [[cDateStrategyMonthlyFixed::ResetWeeks()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeeks()
```
    

- [[cDateStrategyMonthlyFixed::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetOnAnyWeek()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnAnyWeek(boolean $allow)
```
    

- [[cDateStrategyMonthlyFixed::SetOnLastWeek()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnLastWeek(boolean $allow)
```
    

- [[cDateStrategyMonthlyFixed::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthlyFixed::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

