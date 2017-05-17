libdatephp\\cDateStrategySimpleInterval
-------


* Class name: cDateStrategySimpleInterval
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategySimpleInterval is a container for dates, which occour after each n days.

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



-   [[cDateStrategySimpleInterval::$m_date_start]]


-   [[cDateStrategySimpleInterval::$m_days_period]]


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


* [[cDateStrategySimpleInterval::DirectionAsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::DirectionAsString(integer $direction)
```



* [[cDateStrategySimpleInterval::IsBetweenLimits()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```



* [[cDateStrategySimpleInterval::IsOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsOverflow(\libdatephp\cDate $dt)
```



* [[cDateStrategySimpleInterval::IsUnderflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```



* [[cDateStrategySimpleInterval::PrintParameters()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::PrintParameters($obj_date_calc_from, $obj_date_calc_to)
```



* [[cDateStrategySimpleInterval::SetSpecialDaysFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```



* [[cDateStrategySimpleInterval::SetStartEndDatesFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```



* [[cDateStrategySimpleInterval::doPrint()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```



* [[cDateStrategySimpleInterval::id2msg()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```


