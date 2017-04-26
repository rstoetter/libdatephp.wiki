libdatephp\\cDateStrategyMonthly
-------


* Class name: cDateStrategyMonthly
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


## constants of class cDateStrategyMonthly
----------



- [[cDateStrategyMonthly::DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthly::DIRECTION_FORWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyMonthly::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyMonthly
----------



-   [[cDateStrategyMonthly::$apr]]


-   [[cDateStrategyMonthly::$aug]]


-   [[cDateStrategyMonthly::$d01]]


-   [[cDateStrategyMonthly::$d02]]


-   [[cDateStrategyMonthly::$d03]]


-   [[cDateStrategyMonthly::$d04]]


-   [[cDateStrategyMonthly::$d05]]


-   [[cDateStrategyMonthly::$d06]]


-   [[cDateStrategyMonthly::$d07]]


-   [[cDateStrategyMonthly::$d08]]


-   [[cDateStrategyMonthly::$d09]]


-   [[cDateStrategyMonthly::$d10]]


-   [[cDateStrategyMonthly::$d11]]


-   [[cDateStrategyMonthly::$d12]]


-   [[cDateStrategyMonthly::$d13]]


-   [[cDateStrategyMonthly::$d14]]


-   [[cDateStrategyMonthly::$d15]]


-   [[cDateStrategyMonthly::$d16]]


-   [[cDateStrategyMonthly::$d17]]


-   [[cDateStrategyMonthly::$d18]]


-   [[cDateStrategyMonthly::$d19]]


-   [[cDateStrategyMonthly::$d20]]


-   [[cDateStrategyMonthly::$d21]]


-   [[cDateStrategyMonthly::$d22]]


-   [[cDateStrategyMonthly::$d23]]


-   [[cDateStrategyMonthly::$d24]]


-   [[cDateStrategyMonthly::$d25]]


-   [[cDateStrategyMonthly::$d26]]


-   [[cDateStrategyMonthly::$d27]]


-   [[cDateStrategyMonthly::$d28]]


-   [[cDateStrategyMonthly::$d29]]


-   [[cDateStrategyMonthly::$d30]]


-   [[cDateStrategyMonthly::$d31]]


-   [[cDateStrategyMonthly::$dec]]


-   [[cDateStrategyMonthly::$feb]]


-   [[cDateStrategyMonthly::$jan]]


-   [[cDateStrategyMonthly::$jul]]


-   [[cDateStrategyMonthly::$jun]]


-   [[cDateStrategyMonthly::$m_directionOnCelebrity]]


-   [[cDateStrategyMonthly::$m_directionOnHoliday]]


-   [[cDateStrategyMonthly::$m_directionOnImpossible]]


-   [[cDateStrategyMonthly::$m_directionOnSaturday]]


-   [[cDateStrategyMonthly::$m_directionOnSunday]]


-   [[cDateStrategyMonthly::$m_end_date]]


-   static  [[cDateStrategyMonthly::$m_language]]


-   [[cDateStrategyMonthly::$m_start_date]]


-   [[cDateStrategyMonthly::$mar]]


-   [[cDateStrategyMonthly::$may]]


-   [[cDateStrategyMonthly::$nov]]


-   [[cDateStrategyMonthly::$oct]]


-   [[cDateStrategyMonthly::$sep]]



## methods of class cDateStrategyMonthly
-------


- [[cDateStrategyMonthly::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::CalculateExceptions()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::CalculateExceptions()
```
    

- [[cDateStrategyMonthly::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetApr()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetApr()
```
    

- [[cDateStrategyMonthly::SetAug()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetAug()
```
    

- [[cDateStrategyMonthly::SetDay01()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay01()
```
    

- [[cDateStrategyMonthly::SetDay02()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay02()
```
    

- [[cDateStrategyMonthly::SetDay03()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay03()
```
    

- [[cDateStrategyMonthly::SetDay04()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay04()
```
    

- [[cDateStrategyMonthly::SetDay05()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay05()
```
    

- [[cDateStrategyMonthly::SetDay06()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay06()
```
    

- [[cDateStrategyMonthly::SetDay07()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay07()
```
    

- [[cDateStrategyMonthly::SetDay08()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay08()
```
    

- [[cDateStrategyMonthly::SetDay09()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay09()
```
    

- [[cDateStrategyMonthly::SetDay10()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay10()
```
    

- [[cDateStrategyMonthly::SetDay11()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay11()
```
    

- [[cDateStrategyMonthly::SetDay12()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay12()
```
    

- [[cDateStrategyMonthly::SetDay13()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay13()
```
    

- [[cDateStrategyMonthly::SetDay14()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay14()
```
    

- [[cDateStrategyMonthly::SetDay15()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay15()
```
    

- [[cDateStrategyMonthly::SetDay16()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay16()
```
    

- [[cDateStrategyMonthly::SetDay17()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay17()
```
    

- [[cDateStrategyMonthly::SetDay18()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay18()
```
    

- [[cDateStrategyMonthly::SetDay19()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay19()
```
    

- [[cDateStrategyMonthly::SetDay20()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay20()
```
    

- [[cDateStrategyMonthly::SetDay21()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay21()
```
    

- [[cDateStrategyMonthly::SetDay22()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay22()
```
    

- [[cDateStrategyMonthly::SetDay23()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay23()
```
    

- [[cDateStrategyMonthly::SetDay24()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay24()
```
    

- [[cDateStrategyMonthly::SetDay25()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay25()
```
    

- [[cDateStrategyMonthly::SetDay26()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay26()
```
    

- [[cDateStrategyMonthly::SetDay27()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay27()
```
    

- [[cDateStrategyMonthly::SetDay28()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay28()
```
    

- [[cDateStrategyMonthly::SetDay29()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay29()
```
    

- [[cDateStrategyMonthly::SetDay30()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay30()
```
    

- [[cDateStrategyMonthly::SetDay31()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay31()
```
    

- [[cDateStrategyMonthly::SetDec()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDec()
```
    

- [[cDateStrategyMonthly::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetFeb()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetFeb()
```
    

- [[cDateStrategyMonthly::SetJan()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJan()
```
    

- [[cDateStrategyMonthly::SetJul()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJul()
```
    

- [[cDateStrategyMonthly::SetJun()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJun()
```
    

- [[cDateStrategyMonthly::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetMar()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetMar()
```
    

- [[cDateStrategyMonthly::SetMay()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetMay()
```
    

- [[cDateStrategyMonthly::SetNov()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetNov()
```
    

- [[cDateStrategyMonthly::SetOct()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetOct()
```
    

- [[cDateStrategyMonthly::SetSep()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetSep()
```
    

- [[cDateStrategyMonthly::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::cDateStrategyMonthly()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::cDateStrategyMonthly()
```
    

- [[cDateStrategyMonthly::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)


- [[cDateStrategyMonthly::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```
    * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy.md)

