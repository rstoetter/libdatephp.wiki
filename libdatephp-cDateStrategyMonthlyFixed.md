libdatephp\\cDateStrategyMonthlyFixed
-------


* Class name: cDateStrategyMonthlyFixed
* Namespace: libdatephp
* Parent class: [libdatephp\cDateStrategy](libdatephp-cDateStrategy)



The class cDateStrategyMonthlyFixed calculates recurring monthly events based on weeknumber(s) or day(s) of week base. It is specialized to find one or some events
in the weeks, which are part of a certain week number or when the date falls onto a special day number . Certain events in certain weeks. For example it can solve
the problem to find matching events for the second thursday and friday in a month.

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



-   [[cDateStrategyMonthlyFixed::$m_a_selected_week_days]]


-   [[cDateStrategyMonthlyFixed::$m_a_selected_weeks]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnCelebrity]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnHoliday]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnImpossible]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnSaturday]]


-   [[cDateStrategyMonthlyFixed::$m_directionOnSunday]]


-   [[cDateStrategyMonthlyFixed::$m_end_date]]


-   static  [[cDateStrategyMonthlyFixed::$m_language]]


-   [[cDateStrategyMonthlyFixed::$m_on_any_week]]


-   [[cDateStrategyMonthlyFixed::$m_on_last_week]]


-   [[cDateStrategyMonthlyFixed::$m_start_date]]



## methods of class cDateStrategyMonthlyFixed
-------


* [[cDateStrategyMonthlyFixed::AdjustWeek()]]



* [[cDateStrategyMonthlyFixed::AdjustWeekDay()]]



* [[cDateStrategyMonthlyFixed::AdjustYearMonth()]]



* [[cDateStrategyMonthlyFixed::CheckWeek()]]



* [[cDateStrategyMonthlyFixed::DirectionAsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::DirectionAsString(integer $direction)
```



* [[cDateStrategyMonthlyFixed::FirstWeekday()]]



* [[cDateStrategyMonthlyFixed::IsBetweenLimits()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits($dt)
```



* [[cDateStrategyMonthlyFixed::IsGoodDate()]]



* [[cDateStrategyMonthlyFixed::IsOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsOverflow(\libdatephp\cDate $dt)
```



* [[cDateStrategyMonthlyFixed::IsUnderflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow($dt)
```



* [[cDateStrategyMonthlyFixed::PrintDaysAndWeeks()]]



* [[cDateStrategyMonthlyFixed::PrintParameters()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::PrintParameters($obj_date_calc_from, $obj_date_calc_to)
```



* [[cDateStrategyMonthlyFixed::SetSpecialDaysFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```



* [[cDateStrategyMonthlyFixed::SetStartEndDatesFromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```



* [[cDateStrategyMonthlyFixed::WOM2WOY()]]



* [[cDateStrategyMonthlyFixed::WOY2WOM()]]



* [[cDateStrategyMonthlyFixed::doPrint()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     private  mixed libdatephp\cDateStrategy::doPrint($dt, $follower)
```



* [[cDateStrategyMonthlyFixed::id2msg()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     protected  string libdatephp\cDateStrategy::id2msg($id)
```


