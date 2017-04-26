libdatephp\\cDateStrategyDaily
-------


* Class name: cDateStrategyDaily
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)



The class cDateStrategyDaily calculates recurring daily events. It is specialized to find events from a specific day on, which occur daily in a certain period of time.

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


## constants of class cDateStrategyDaily
----------



- [[cDateStrategyDaily::DIRECTION_BACKWARD]] 

- [[cDateStrategyDaily::DIRECTION_FORWARD]] 

- [[cDateStrategyDaily::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyDaily::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyDaily::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyDaily::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyDailyr
----------



-   static  [[cDateStrategyDaily::$m_a_celebrities]]


-   [[cDateStrategyDaily::$m_a_holidays]]


-   static  [[cDateStrategyDaily::$m_debug]]



## methods of class cDateStrategyDaily
-------


- [[cDateStrategyDaily::AddCelebrity()]]

     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::AddHoliday()]]

     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::AsString()]]

     public  abstract  string libdatephp\cDateStrategy::AsString()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::FillForm()]]

     public  mixed libdatephp\cDateStrategy::FillForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::FromForm()]]

     public  mixed libdatephp\cDateStrategy::FromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::FromString()]]

     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetArray()]]

     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetEndDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetFirstDate()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetFollower()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetNextEventDate()]]

     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetPredecessor()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStartDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStrategyCelebrity()]]

     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStrategyHoliday()]]

     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStrategyImpossible()]]

     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStrategySaturday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::GetStrategySunday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySunday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::HasEndDate()]]

     public  boolean libdatephp\cDateStrategy::HasEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsBetweenLimits()]]

     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsCelebrity()]]

     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsEventDate()]]

     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsHoliday()]]

     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsHolidayOrCelebrity()]]

     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsOverflow()]]

     protected  boolean libdatephp\cDateStrategy::IsOverflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsUnderflow()]]

     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::IsValid()]]

     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::MoveDateIfNecessary()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::Reset()]]

     public  mixed libdatephp\cDateStrategy::Reset()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::ResetCelebrities()]]

     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::ResetHolidays()]]

     public  mixed libdatephp\cDateStrategy::ResetHolidays()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetEndDate()]]

     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetLanguage()]]

     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetSpecialDaysFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStartDate()]]

     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStartEndDatesFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStrategyCelebrity()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStrategyHoliday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStrategyImpossible()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStrategySaturday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::SetStrategySunday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::__construct()]]

     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::doPrint()]]

     private  mixed libdatephp\cDateStrategy::doPrint()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDaily::id2msg()]]

     protected  string libdatephp\cDateStrategy::id2msg()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

