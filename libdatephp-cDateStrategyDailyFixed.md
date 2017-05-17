libdatephp\\cDateStrategyDailyFixed
-------


* Class name: cDateStrategyDailyFixed
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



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
- GetFirstDate( )
- FromString( )
- GetNextEventSlot( )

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


* [[cDateStrategyDailyFixed::DirectionAsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::DirectionAsString(integer $direction)
```



* [[cDateStrategyDailyFixed::IsBetweenLimits()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```



* [[cDateStrategyDailyFixed::IsOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsOverflow(\libdatephp\cDate $dt)
```



* [[cDateStrategyDailyFixed::IsUnderflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```



* [[cDateStrategyDailyFixed::PrintParameters()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::PrintParameters($obj_date_calc_from, $obj_date_calc_to)
```



* [[cDateStrategyDailyFixed::ScheduleLazy()]]



* [[cDateStrategyDailyFixed::SetSpecialDaysFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```



* [[cDateStrategyDailyFixed::SetStartEndDatesFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```



* [[cDateStrategyDailyFixed::doPrint()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```



* [[cDateStrategyDailyFixed::id2msg()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```


