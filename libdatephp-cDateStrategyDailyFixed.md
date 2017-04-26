libdatephp\\cDateStrategyDailyFixed
-------


* Class name: cDateStrategyDailyFixed
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)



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



-   [[cDateStrategyDailyFixed::$m_day_number]]


-   [[cDateStrategyDailyFixed::$m_directionOnCelebrity]]


-   [[cDateStrategyDailyFixed::$m_directionOnHoliday]]


-   [[cDateStrategyDailyFixed::$m_directionOnImpossible]]


-   [[cDateStrategyDailyFixed::$m_directionOnSaturday]]


-   [[cDateStrategyDailyFixed::$m_directionOnSunday]]


-   [[cDateStrategyDailyFixed::$m_end_date]]


-   static  [[cDateStrategyDailyFixed::$m_language]]


-   [[cDateStrategyDailyFixed::$m_start_date]]


-   [[cDateStrategyDailyFixed::$m_type_period]]



## methods of class cDateStrategyDailyFixed
-------


- [[cDateStrategyDailyFixed::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetDayNumber()]]
```
     public  integer libdatephp\cDateStrategyDailyFixed::GetDayNumber()
```
    

- [[cDateStrategyDailyFixed::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetPeriodType()]]
```
     public  integer libdatephp\cDateStrategyDailyFixed::GetPeriodType()
```
    

- [[cDateStrategyDailyFixed::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::ScheduleLazy()]]
```
     private  void libdatephp\cDateStrategyDailyFixed::ScheduleLazy(\libdatephp\cDate $date_test, \libdatephp\cDate $date_start, integer $direction)
```
    

- [[cDateStrategyDailyFixed::SetDayNumber()]]
```
     public  mixed libdatephp\cDateStrategyDailyFixed::SetDayNumber()
```
    

- [[cDateStrategyDailyFixed::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetPeriodType()]]
```
     public  mixed libdatephp\cDateStrategyDailyFixed::SetPeriodType()
```
    

- [[cDateStrategyDailyFixed::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyDailyFixed::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

