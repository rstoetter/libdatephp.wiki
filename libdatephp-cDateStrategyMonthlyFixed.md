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



-   static  [[cDateStrategyMonthlyFixed::$m_a_celebrities]]


-   [[cDateStrategyMonthlyFixed::$m_a_holidays]]


-   [[cDateStrategyMonthlyFixed::$m_debug]]



## methods of class cDateStrategyMonthlyFixed
-------


* [[cDateStrategyMonthlyFixed::AddCelebrity()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```



* [[cDateStrategyMonthlyFixed::AddHoliday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```



* [[cDateStrategyMonthlyFixed::AddWeek()]]



* [[cDateStrategyMonthlyFixed::AddWeekDay()]]



* [[cDateStrategyMonthlyFixed::AdjustedUnderOverflow()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::AdjustedUnderOverflow(\libdatephp\cDate $date_test, integer $direction)
```



* [[cDateStrategyMonthlyFixed::AsString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```



* [[cDateStrategyMonthlyFixed::Dump()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::Dump(\libdatephp\cDate $obj_date_calc_from, \libdatephp\cDate $obj_date_calc_to, integer $direction)
```



* [[cDateStrategyMonthlyFixed::ExistsWeek()]]



* [[cDateStrategyMonthlyFixed::ExistsWeekDay()]]



* [[cDateStrategyMonthlyFixed::FillForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::FillForm()
```



* [[cDateStrategyMonthlyFixed::FromForm()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::FromForm()
```



* [[cDateStrategyMonthlyFixed::FromString()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```



* [[cDateStrategyMonthlyFixed::GetArray()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```



* [[cDateStrategyMonthlyFixed::GetEndDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```



* [[cDateStrategyMonthlyFixed::GetFirstDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```



* [[cDateStrategyMonthlyFixed::GetFollower()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $date, \libdatephp\cDate $dt_next, integer $direction)
```



* [[cDateStrategyMonthlyFixed::GetFullWeekArray()]]



* [[cDateStrategyMonthlyFixed::GetFullWeekDayArray()]]



* [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]



* [[cDateStrategyMonthlyFixed::GetNextEventDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```



* [[cDateStrategyMonthlyFixed::GetNextEventSlot()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetNextEventSlot(\libdatephp\cDate $obj_date, integer $direction)
```



* [[cDateStrategyMonthlyFixed::GetPredecessor()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```



* [[cDateStrategyMonthlyFixed::GetStartDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```



* [[cDateStrategyMonthlyFixed::GetStrategyCelebrity()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```



* [[cDateStrategyMonthlyFixed::GetStrategyHoliday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```



* [[cDateStrategyMonthlyFixed::GetStrategyImpossible()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```



* [[cDateStrategyMonthlyFixed::GetStrategySaturday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```



* [[cDateStrategyMonthlyFixed::GetStrategySunday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```



* [[cDateStrategyMonthlyFixed::GetWeekArray()]]



* [[cDateStrategyMonthlyFixed::GetWeekDayArray()]]



* [[cDateStrategyMonthlyFixed::HasEndDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```



* [[cDateStrategyMonthlyFixed::IsCelebrity()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```



* [[cDateStrategyMonthlyFixed::IsEventDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```



* [[cDateStrategyMonthlyFixed::IsHoliday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```



* [[cDateStrategyMonthlyFixed::IsHolidayOrCelebrity()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```



* [[cDateStrategyMonthlyFixed::IsValid()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```



* [[cDateStrategyMonthlyFixed::MoveDateIfNecessary()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```



* [[cDateStrategyMonthlyFixed::OnAnyWeek()]]



* [[cDateStrategyMonthlyFixed::OnLastWeek()]]



* [[cDateStrategyMonthlyFixed::RemoveWeek()]]



* [[cDateStrategyMonthlyFixed::RemoveWeekDay()]]



* [[cDateStrategyMonthlyFixed::Reset()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::Reset()
```



* [[cDateStrategyMonthlyFixed::ResetCelebrities()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```



* [[cDateStrategyMonthlyFixed::ResetHolidays()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```



* [[cDateStrategyMonthlyFixed::ResetWeekDays()]]



* [[cDateStrategyMonthlyFixed::ResetWeekNumbers()]]



* [[cDateStrategyMonthlyFixed::ResetWeeks()]]



* [[cDateStrategyMonthlyFixed::SetEndDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetEndDate(\libdatephp\cDate $obj_date)
```



* [[cDateStrategyMonthlyFixed::SetLanguage()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetLanguage(string $language)
```



* [[cDateStrategyMonthlyFixed::SetOnAnyWeek()]]



* [[cDateStrategyMonthlyFixed::SetOnLastWeek()]]



* [[cDateStrategyMonthlyFixed::SetStartDate()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStartDate(\libdatephp\cDate $obj_date)
```



* [[cDateStrategyMonthlyFixed::SetStrategyCelebrity()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```



* [[cDateStrategyMonthlyFixed::SetStrategyHoliday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```



* [[cDateStrategyMonthlyFixed::SetStrategyImpossible()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```



* [[cDateStrategyMonthlyFixed::SetStrategySaturday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```



* [[cDateStrategyMonthlyFixed::SetStrategySunday()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```



* [[cDateStrategyMonthlyFixed::__construct()]]

  * This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```


