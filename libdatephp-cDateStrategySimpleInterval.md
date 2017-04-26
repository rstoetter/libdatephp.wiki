libdatephp\\cDateStrategySimpleInterval
-------


* Class name: cDateStrategySimpleInterval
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
- GetFollower( )
- GetFirstDate( )
- FromString( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays


## constants of class cDateStrategySimpleInterval
----------



- [[cDateStrategySimpleInterval::DIRECTION_BACKWARD]] 

- [[cDateStrategySimpleInterval::DIRECTION_FORWARD]] 

- [[cDateStrategySimpleInterval::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategySimpleInterval::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategySimpleInterval::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategySimpleInterval::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategySimpleInterval
----------



-   [[cDateStrategySimpleInterval::$daysPeriod]]


-   [[cDateStrategySimpleInterval::$m_directionOnCelebrity]]


-   [[cDateStrategySimpleInterval::$m_directionOnHoliday]]


-   [[cDateStrategySimpleInterval::$m_directionOnImpossible]]


-   [[cDateStrategySimpleInterval::$m_directionOnSaturday]]


-   [[cDateStrategySimpleInterval::$m_directionOnSunday]]


-   [[cDateStrategySimpleInterval::$m_end_date]]


-   static  [[cDateStrategySimpleInterval::$m_language]]


-   [[cDateStrategySimpleInterval::$m_start_date]]



## methods of class cDateStrategySimpleInterval
-------


- [[cDateStrategySimpleInterval::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetPeriodLen()]]
```
     public  mixed libdatephp\cDateStrategySimpleInterval::GetPeriodLen()
```
    

- [[cDateStrategySimpleInterval::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetPeriodLen()]]
```
     public  mixed libdatephp\cDateStrategySimpleInterval::SetPeriodLen()
```
    

- [[cDateStrategySimpleInterval::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::cDateStrategySimpleInterval()]]
```
     public  mixed libdatephp\cDateStrategySimpleInterval::cDateStrategySimpleInterval()
```
    

- [[cDateStrategySimpleInterval::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategySimpleInterval::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

