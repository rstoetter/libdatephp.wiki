libdatephp\\cDateStrategyMonthly
-------


* Class name: cDateStrategyMonthly
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyMonthly calculates recurring monthly events based on daynumber(s) or monthnumber(s). It is specialized to find one or some events
in the months, which are examined. Certain events in certain months. For example it can solve the problem to find
matching events for the fith and seventh day of a month in the months april and december.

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



-   [[cDateStrategyMonthly::$m_a_selected_days]]


-   [[cDateStrategyMonthly::$m_a_selected_months]]


-   [[cDateStrategyMonthly::$m_directionOnCelebrity]]


-   [[cDateStrategyMonthly::$m_directionOnHoliday]]


-   [[cDateStrategyMonthly::$m_directionOnImpossible]]


-   [[cDateStrategyMonthly::$m_directionOnSaturday]]


-   [[cDateStrategyMonthly::$m_directionOnSunday]]


-   [[cDateStrategyMonthly::$m_end_date]]


-   static  [[cDateStrategyMonthly::$m_language]]


-   [[cDateStrategyMonthly::$m_start_date]]



## methods of class cDateStrategyMonthly
-------


* [[cDateStrategyMonthly::DirectionAsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::DirectionAsString(integer $direction)
```



* [[cDateStrategyMonthly::IsBetweenLimits()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```



* [[cDateStrategyMonthly::IsOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsOverflow(\libdatephp\cDate $dt)
```



* [[cDateStrategyMonthly::IsUnderflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```



* [[cDateStrategyMonthly::PrintDaysAndMonths()]]



* [[cDateStrategyMonthly::PrintParameters()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::PrintParameters($obj_date_calc_from, $obj_date_calc_to)
```



* [[cDateStrategyMonthly::SetSpecialDaysFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```



* [[cDateStrategyMonthly::SetStartEndDatesFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```



* [[cDateStrategyMonthly::doPrint()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```



* [[cDateStrategyMonthly::id2msg()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```


