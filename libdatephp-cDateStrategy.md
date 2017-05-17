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
- GetFirstDate( )
- FromString( )
- GetNextEventSlot( )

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



-   static  [[cDateStrategy::$m_a_celebrities]]


-   [[cDateStrategy::$m_a_holidays]]


-   [[cDateStrategy::$m_debug]]



## methods of class cDateStrategy
-------


* [[cDateStrategy::AddCelebrity()]]



* [[cDateStrategy::AddHoliday()]]



* [[cDateStrategy::AdjustedUnderOverflow()]]



* [[cDateStrategy::AsString()]]



* [[cDateStrategy::Dump()]]



* [[cDateStrategy::FillForm()]]



* [[cDateStrategy::FromForm()]]



* [[cDateStrategy::FromString()]]



* [[cDateStrategy::GetArray()]]



* [[cDateStrategy::GetEndDate()]]



* [[cDateStrategy::GetFirstDate()]]



* [[cDateStrategy::GetFollower()]]



* [[cDateStrategy::GetNextEventDate()]]



* [[cDateStrategy::GetNextEventSlot()]]



* [[cDateStrategy::GetPredecessor()]]



* [[cDateStrategy::GetStartDate()]]



* [[cDateStrategy::GetStrategyCelebrity()]]



* [[cDateStrategy::GetStrategyHoliday()]]



* [[cDateStrategy::GetStrategyImpossible()]]



* [[cDateStrategy::GetStrategySaturday()]]



* [[cDateStrategy::GetStrategySunday()]]



* [[cDateStrategy::HasEndDate()]]



* [[cDateStrategy::IsCelebrity()]]



* [[cDateStrategy::IsEventDate()]]



* [[cDateStrategy::IsHoliday()]]



* [[cDateStrategy::IsHolidayOrCelebrity()]]



* [[cDateStrategy::IsValid()]]



* [[cDateStrategy::MoveDateIfNecessary()]]



* [[cDateStrategy::Reset()]]



* [[cDateStrategy::ResetCelebrities()]]



* [[cDateStrategy::ResetHolidays()]]



* [[cDateStrategy::SetEndDate()]]



* [[cDateStrategy::SetLanguage()]]



* [[cDateStrategy::SetStartDate()]]



* [[cDateStrategy::SetStrategyCelebrity()]]



* [[cDateStrategy::SetStrategyHoliday()]]



* [[cDateStrategy::SetStrategyImpossible()]]



* [[cDateStrategy::SetStrategySaturday()]]



* [[cDateStrategy::SetStrategySunday()]]



* [[cDateStrategy::__construct()]]


