libdatephp\\cDateStrategyNoInterval
-------


* Class name: cDateStrategyNoInterval
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyNoInterval is a container for date objects, which follow no special pattern. The dates cannot move forward or backward.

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


## constants of class cDateStrategyNoInterval
----------



- [[cDateStrategyNoInterval::DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_ABOLISH]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_BACKWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_FORWARD]] 

- [[cDateStrategyNoInterval::STRATEGY_DIRECTION_LEAVE]] 


## properties of class cDateStrategyNoInterval
----------



-   [[cDateStrategyNoInterval::$m_count]]


-   [[cDateStrategyNoInterval::$m_dates]]


-   [[cDateStrategyNoInterval::$m_directionOnCelebrity]]


-   [[cDateStrategyNoInterval::$m_directionOnHoliday]]


-   [[cDateStrategyNoInterval::$m_directionOnImpossible]]


-   [[cDateStrategyNoInterval::$m_directionOnSaturday]]


-   [[cDateStrategyNoInterval::$m_directionOnSunday]]


-   [[cDateStrategyNoInterval::$m_end_date]]


-   static  [[cDateStrategyNoInterval::$m_language]]


-   [[cDateStrategyNoInterval::$m_start_date]]



## methods of class cDateStrategyNoInterval
-------


* [[cDateStrategyNoInterval::DirectionAsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::DirectionAsString(integer $direction)
```



* [[cDateStrategyNoInterval::IsBetweenLimits()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```



* [[cDateStrategyNoInterval::IsOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsOverflow(\libdatephp\cDate $dt)
```



* [[cDateStrategyNoInterval::IsUnderflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```



* [[cDateStrategyNoInterval::PrintParameters()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::PrintParameters($obj_date_calc_from, $obj_date_calc_to)
```



* [[cDateStrategyNoInterval::SetSpecialDaysFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```



* [[cDateStrategyNoInterval::SetStartEndDatesFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```



* [[cDateStrategyNoInterval::SortArray()]]



* [[cDateStrategyNoInterval::doPrint()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```



* [[cDateStrategyNoInterval::id2msg()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```


