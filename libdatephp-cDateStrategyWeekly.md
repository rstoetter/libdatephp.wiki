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


## properties of class cDateStrategyWeekly
----------



-   [[cDateStrategyWeekly::$m_directionOnCelebrity]]


-   [[cDateStrategyWeekly::$m_directionOnHoliday]]


-   [[cDateStrategyWeekly::$m_directionOnImpossible]]


-   [[cDateStrategyWeekly::$m_directionOnSaturday]]


-   [[cDateStrategyWeekly::$m_directionOnSunday]]


-   [[cDateStrategyWeekly::$m_end_date]]


-   static  [[cDateStrategyWeekly::$m_language]]


-   [[cDateStrategyWeekly::$m_start_date]]


-   [[cDateStrategyWeekly::$nWeeks]]


-   [[cDateStrategyWeekly::$onFriday]]


-   [[cDateStrategyWeekly::$onMonday]]


-   [[cDateStrategyWeekly::$onSaturday]]


-   [[cDateStrategyWeekly::$onSunday]]


-   [[cDateStrategyWeekly::$onThursday]]


-   [[cDateStrategyWeekly::$onTuesday]]


-   [[cDateStrategyWeekly::$onWednesday]]



## methods of class cDateStrategyWeekly
-------


- [[cDateStrategyWeekly::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetFriday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetFriday()
```
    

- [[cDateStrategyWeekly::GetLatestDayNumber()]]
```
     protected  mixed libdatephp\cDateStrategyWeekly::GetLatestDayNumber()
```
    

- [[cDateStrategyWeekly::GetMonday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetMonday()
```
    

- [[cDateStrategyWeekly::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetSaturday()
```
    

- [[cDateStrategyWeekly::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::GetSunday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetSunday()
```
    

- [[cDateStrategyWeekly::GetThursday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetThursday()
```
    

- [[cDateStrategyWeekly::GetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetTuesday()
```
    

- [[cDateStrategyWeekly::GetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetWednesday()
```
    

- [[cDateStrategyWeekly::GetWeeks()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::GetWeeks()
```
    

- [[cDateStrategyWeekly::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetFriday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetFriday()
```
    

- [[cDateStrategyWeekly::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetMonday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetMonday()
```
    

- [[cDateStrategyWeekly::SetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetSaturday()
```
    

- [[cDateStrategyWeekly::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::SetSunday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetSunday()
```
    

- [[cDateStrategyWeekly::SetThursday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetThursday()
```
    

- [[cDateStrategyWeekly::SetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetTuesday()
```
    

- [[cDateStrategyWeekly::SetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetWednesday()
```
    

- [[cDateStrategyWeekly::SetWeeks()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::SetWeeks()
```
    

- [[cDateStrategyWeekly::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::cDateStrategyWeekly()]]
```
     public  mixed libdatephp\cDateStrategyWeekly::cDateStrategyWeekly()
```
    

- [[cDateStrategyWeekly::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyWeekly::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

