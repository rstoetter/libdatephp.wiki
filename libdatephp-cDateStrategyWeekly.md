libdatephp\\cDateStrategyWeekly
-------


* Class name: cDateStrategyWeekly
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)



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


## constants of class cDateStrategyWeekly
----------



- [[cDateStrategyWeekly::DIRECTION_BACKWARD]] 

- [[cDateStrategyWeekly::DIRECTION_FORWARD]] 

- [[cDateStrategyWeekly::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyWeekly::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyWeekly::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyWeekly::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyWeeklyr
----------



-   static  [[cDateStrategyWeekly::$m_a_celebrities]]


-   [[cDateStrategyWeekly::$m_a_holidays]]


-   static  [[cDateStrategyWeekly::$m_debug]]



## methods of class cDateStrategyWeekly
-------


- [[cDateStrategyWeekly::AddCelebrity()]]

     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::AddHoliday()]]

     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::AsString()]]

     public  abstract  string libdatephp\cDateStrategy::AsString()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FillForm()]]

     public  mixed libdatephp\cDateStrategy::FillForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FromForm()]]

     public  mixed libdatephp\cDateStrategy::FromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FromString()]]

     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetArray()]]

     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetEndDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFirstDate()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFollower()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFriday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetFriday($set)
    

- [[cDateStrategyWeekly::GetLatestDayNumber()]]

     protected  mixed libdatephp\cDateStrategyWeekly::GetLatestDayNumber()
    

- [[cDateStrategyWeekly::GetMonday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetMonday($set)
    

- [[cDateStrategyWeekly::GetNextEventDate()]]

     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetPredecessor()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetSaturday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetSaturday($set)
    

- [[cDateStrategyWeekly::GetStartDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyCelebrity()]]

     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyHoliday()]]

     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyImpossible()]]

     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategySaturday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategySunday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySunday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetSunday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetSunday($set)
    

- [[cDateStrategyWeekly::GetThursday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetThursday($set)
    

- [[cDateStrategyWeekly::GetTuesday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetTuesday($set)
    

- [[cDateStrategyWeekly::GetWednesday()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetWednesday($set)
    

- [[cDateStrategyWeekly::GetWeeks()]]

     public  mixed libdatephp\cDateStrategyWeekly::GetWeeks()
    

- [[cDateStrategyWeekly::HasEndDate()]]

     public  boolean libdatephp\cDateStrategy::HasEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsBetweenLimits()]]

     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsCelebrity()]]

     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsEventDate()]]

     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsHoliday()]]

     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsHolidayOrCelebrity()]]

     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsOverflow()]]

     protected  boolean libdatephp\cDateStrategy::IsOverflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsUnderflow()]]

     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsValid()]]

     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::MoveDateIfNecessary()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::Reset()]]

     public  mixed libdatephp\cDateStrategy::Reset()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::ResetCelebrities()]]

     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::ResetHolidays()]]

     public  mixed libdatephp\cDateStrategy::ResetHolidays()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetEndDate()]]

     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetFriday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetFriday($set)
    

- [[cDateStrategyWeekly::SetLanguage()]]

     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetMonday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetMonday($set)
    

- [[cDateStrategyWeekly::SetSaturday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetSaturday($set)
    

- [[cDateStrategyWeekly::SetSpecialDaysFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStartDate()]]

     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStartEndDatesFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyCelebrity()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyHoliday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyImpossible()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategySaturday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategySunday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetSunday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetSunday($set)
    

- [[cDateStrategyWeekly::SetThursday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetThursday($set)
    

- [[cDateStrategyWeekly::SetTuesday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetTuesday($set)
    

- [[cDateStrategyWeekly::SetWednesday()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetWednesday($set)
    

- [[cDateStrategyWeekly::SetWeeks()]]

     public  mixed libdatephp\cDateStrategyWeekly::SetWeeks($set)
    

- [[cDateStrategyWeekly::__construct()]]

     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::cDateStrategyWeekly()]]

     public  mixed libdatephp\cDateStrategyWeekly::cDateStrategyWeekly($str)
    

- [[cDateStrategyWeekly::doPrint()]]

     private  mixed libdatephp\cDateStrategy::doPrint()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::id2msg()]]

     protected  string libdatephp\cDateStrategy::id2msg()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

