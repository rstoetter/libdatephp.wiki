libdatephp\\cDateStrategyNoInterval
-------


* Class name: cDateStrategyNoInterval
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


## constants of class cDateStrategyNoInterval
----------



- [[cDateStrategyNoInterval::DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyNoIntervalr
----------



-   static  [[cDateStrategyNoInterval::$m_a_celebrities]]


-   [[cDateStrategyNoInterval::$m_a_holidays]]


-   static  [[cDateStrategyNoInterval::$m_debug]]



## methods of class cDateStrategyNoInterval
-------


- [[cDateStrategyNoInterval::AddCelebrity()]]

     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::AddDate()]]

     public  mixed libdatephp\cDateStrategyNoInterval::AddDate($dateObj)
    

- [[cDateStrategyNoInterval::AddHoliday()]]

     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::AsString()]]

     public  abstract  string libdatephp\cDateStrategy::AsString()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::ContainsDate()]]

     public  mixed libdatephp\cDateStrategyNoInterval::ContainsDate($dt)
    

- [[cDateStrategyNoInterval::FillForm()]]

     public  mixed libdatephp\cDateStrategy::FillForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::FromForm()]]

     public  mixed libdatephp\cDateStrategy::FromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::FromString()]]

     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetArray()]]

     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetEndDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetFirstDate()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetFollower()]]

     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetNextDate()]]

     public  mixed libdatephp\cDateStrategyNoInterval::GetNextDate($datestart, $dateisfirst)
    

- [[cDateStrategyNoInterval::GetNextEventDate()]]

     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetPredecessor()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStartDate()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStrategyCelebrity()]]

     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStrategyHoliday()]]

     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStrategyImpossible()]]

     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStrategySaturday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::GetStrategySunday()]]

     public  integer libdatephp\cDateStrategy::GetStrategySunday()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::HasEndDate()]]

     public  boolean libdatephp\cDateStrategy::HasEndDate()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsBetweenLimits()]]

     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsCelebrity()]]

     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsDate()]]

     public  mixed libdatephp\cDateStrategyNoInterval::IsDate($dateObj)
    

- [[cDateStrategyNoInterval::IsEventDate()]]

     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsHoliday()]]

     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsHolidayOrCelebrity()]]

     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsOverflow()]]

     protected  boolean libdatephp\cDateStrategy::IsOverflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsUnderflow()]]

     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::IsValid()]]

     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::MoveDateIfNecessary()]]

     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::OutAry()]]

     private  mixed libdatephp\cDateStrategyNoInterval::OutAry()
    

- [[cDateStrategyNoInterval::Reset()]]

     public  mixed libdatephp\cDateStrategy::Reset()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::ResetCelebrities()]]

     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::ResetHolidays()]]

     public  mixed libdatephp\cDateStrategy::ResetHolidays()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetEndDate()]]

     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetLanguage()]]

     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetSpecialDaysFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStartDate()]]

     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStartEndDatesFromForm()]]

     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStrategyCelebrity()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStrategyHoliday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStrategyImpossible()]]

     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStrategySaturday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::SetStrategySunday()]]

     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::__construct()]]

     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::cDateStrategyNoInterval()]]

     public  mixed libdatephp\cDateStrategyNoInterval::cDateStrategyNoInterval($str)
    

- [[cDateStrategyNoInterval::doPrint()]]

     private  mixed libdatephp\cDateStrategy::doPrint()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::id2msg()]]

     protected  string libdatephp\cDateStrategy::id2msg()
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyNoInterval::qsort()]]

     protected  mixed libdatephp\cDateStrategyNoInterval::qsort()
    

- [[cDateStrategyNoInterval::qsort_do()]]

     private  mixed libdatephp\cDateStrategyNoInterval::qsort_do()
    

- [[cDateStrategyNoInterval::qsort_partition()]]

     private  mixed libdatephp\cDateStrategyNoInterval::qsort_partition()
    
