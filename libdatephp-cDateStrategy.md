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
- GetFollower( )
- GetFirstDate( )
- FromString( )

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



-   [[cDateStrategy::$m_directionOnCelebrity]]


-   [[cDateStrategy::$m_directionOnHoliday]]


-   [[cDateStrategy::$m_directionOnImpossible]]


-   [[cDateStrategy::$m_directionOnSaturday]]


-   [[cDateStrategy::$m_directionOnSunday]]


-   [[cDateStrategy::$m_end_date]]


-   static  [[cDateStrategy::$m_language]]


-   [[cDateStrategy::$m_start_date]]



## methods of class cDateStrategy
-------


- [[cDateStrategy::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    

- [[cDateStrategy::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    

- [[cDateStrategy::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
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
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    

- [[cDateStrategy::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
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
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    

- [[cDateStrategy::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    

- [[cDateStrategy::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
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
    

- [[cDateStrategy::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    

- [[cDateStrategy::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    

- [[cDateStrategy::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    

- [[cDateStrategy::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    

- [[cDateStrategy::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    

- [[cDateStrategy::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    

- [[cDateStrategy::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    

- [[cDateStrategy::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    

- [[cDateStrategy::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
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
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    

- [[cDateStrategy::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    

- [[cDateStrategy::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    

- [[cDateStrategy::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    

- [[cDateStrategy::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    

- [[cDateStrategy::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    

- [[cDateStrategy::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    

- [[cDateStrategy::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    

- [[cDateStrategy::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    

- [[cDateStrategy::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    

- [[cDateStrategy::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    

- [[cDateStrategy::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    

- [[cDateStrategy::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    
