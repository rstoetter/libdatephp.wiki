libdatephp\\cDateStrategyMonthlyFixed
-------


* Class name: cDateStrategyMonthlyFixed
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



-   [[cDateStrategyMonthlyFixed::$m_directionOnCelebrity]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnHoliday]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnImpossible]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnSaturday]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnSunday]]


-   [[cDateStrategyMonthlyFixed::$m_end_date]]


-   static  [[cDateStrategyMonthlyFixed::$m_language]]


-   [[cDateStrategyMonthlyFixed::$m_start_date]]


-   [[cDateStrategyMonthlyFixed::$onFifth]]


-   [[cDateStrategyMonthlyFixed::$onFirst]]


-   [[cDateStrategyMonthlyFixed::$onFourth]]


-   [[cDateStrategyMonthlyFixed::$onFriday]]


-   [[cDateStrategyMonthlyFixed::$onLast]]


-   [[cDateStrategyMonthlyFixed::$onMonday]]


-   [[cDateStrategyMonthlyFixed::$onSaturday]]


-   [[cDateStrategyMonthlyFixed::$onSecond]]


-   [[cDateStrategyMonthlyFixed::$onSunday]]


-   [[cDateStrategyMonthlyFixed::$onThird]]


-   [[cDateStrategyMonthlyFixed::$onThursday]]


-   [[cDateStrategyMonthlyFixed::$onTuesday]]


-   [[cDateStrategyMonthlyFixed::$onWednesday]]



## methods of class cDateStrategyMonthlyFixed
-------


- [[cDateStrategyMonthlyFixed::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetFriday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetFriday()
```
    

- [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetLatestDayNumber()
```
    

- [[cDateStrategyMonthlyFixed::GetMonday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetMonday()
```
    

- [[cDateStrategyMonthlyFixed::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetOnFifth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFifth()
```
    

- [[cDateStrategyMonthlyFixed::GetOnFirst()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFirst()
```
    

- [[cDateStrategyMonthlyFixed::GetOnFourth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnFourth()
```
    

- [[cDateStrategyMonthlyFixed::GetOnLast()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnLast()
```
    

- [[cDateStrategyMonthlyFixed::GetOnSecond()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnSecond()
```
    

- [[cDateStrategyMonthlyFixed::GetOnThird()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetOnThird()
```
    

- [[cDateStrategyMonthlyFixed::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetSaturday()
```
    

- [[cDateStrategyMonthlyFixed::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::GetSunday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetSunday()
```
    

- [[cDateStrategyMonthlyFixed::GetThursday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetThursday()
```
    

- [[cDateStrategyMonthlyFixed::GetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetTuesday()
```
    

- [[cDateStrategyMonthlyFixed::GetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::GetWednesday()
```
    

- [[cDateStrategyMonthlyFixed::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::ResetWeekNumbers()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekNumbers()
```
    

- [[cDateStrategyMonthlyFixed::ResetWeekdays()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::ResetWeekdays()
```
    

- [[cDateStrategyMonthlyFixed::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetFriday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetFriday()
```
    

- [[cDateStrategyMonthlyFixed::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetMonday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetMonday()
```
    

- [[cDateStrategyMonthlyFixed::SetOnFifth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFifth()
```
    

- [[cDateStrategyMonthlyFixed::SetOnFirst()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFirst()
```
    

- [[cDateStrategyMonthlyFixed::SetOnFourth()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnFourth()
```
    

- [[cDateStrategyMonthlyFixed::SetOnLast()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnLast()
```
    

- [[cDateStrategyMonthlyFixed::SetOnSecond()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnSecond()
```
    

- [[cDateStrategyMonthlyFixed::SetOnThird()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetOnThird()
```
    

- [[cDateStrategyMonthlyFixed::SetSaturday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetSaturday()
```
    

- [[cDateStrategyMonthlyFixed::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::SetSunday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetSunday()
```
    

- [[cDateStrategyMonthlyFixed::SetThursday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetThursday()
```
    

- [[cDateStrategyMonthlyFixed::SetTuesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetTuesday()
```
    

- [[cDateStrategyMonthlyFixed::SetWednesday()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::SetWednesday()
```
    

- [[cDateStrategyMonthlyFixed::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::cDateStrategyMonthlyFixed()]]
```
     public  mixed libdatephp\cDateStrategyMonthlyFixed::cDateStrategyMonthlyFixed()
```
    

- [[cDateStrategyMonthlyFixed::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthlyFixed::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

