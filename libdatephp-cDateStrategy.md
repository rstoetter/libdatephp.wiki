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


* [[cDateStrategy::DirectionAsString()]]



* [[cDateStrategy::IsBetweenLimits()]]



* [[cDateStrategy::IsOverflow()]]



* [[cDateStrategy::IsUnderflow()]]



* [[cDateStrategy::PrintParameters()]]



* [[cDateStrategy::SetSpecialDaysFromForm()]]



* [[cDateStrategy::SetStartEndDatesFromForm()]]



* [[cDateStrategy::doPrint()]]



* [[cDateStrategy::id2msg()]]


