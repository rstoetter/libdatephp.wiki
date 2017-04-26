libdatephp\\cDateStrategyMonthly
-------


* Class name: cDateStrategyMonthly
* Namespace: libdatephp
* Parent class: array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)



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



-   static  [[cDateStrategyMonthly::$m_a_celebrities]]


-   [[cDateStrategyMonthly::$m_a_holidays]]


-   static  [[cDateStrategyMonthly::$m_debug]]



## methods of class cDateStrategyMonthly
-------


- [[cDateStrategyMonthly::AddCelebrity()]]
```
     public  static  mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::AddHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::AddHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::AsString()]]
```
     public  abstract  string libdatephp\cDateStrategy::AsString()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::CalculateExceptions()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::CalculateExceptions($year)
```
    

- [[cDateStrategyMonthly::FillForm()]]
```
     public  mixed libdatephp\cDateStrategy::FillForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::FromForm()]]
```
     public  mixed libdatephp\cDateStrategy::FromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::FromString()]]
```
     public  abstract  mixed libdatephp\cDateStrategy::FromString(string $str)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetArray()]]
```
     public  void libdatephp\cDateStrategy::GetArray(array $ary, \libdatephp\cDate $obj_date_start, mixed $obj_date_end, integer $direction, boolean $debug)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetEndDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetFirstDate()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetFollower()]]
```
     public  abstract  \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_next, integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetNextEventDate()]]
```
     public  \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetPredecessor()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date, \libdatephp\cDate $dt_prev)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStartDate()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyCelebrity()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyCelebrity()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyHoliday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyHoliday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategyImpossible()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategyImpossible()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategySaturday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySaturday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::GetStrategySunday()]]
```
     public  integer libdatephp\cDateStrategy::GetStrategySunday()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::HasEndDate()]]
```
     public  boolean libdatephp\cDateStrategy::HasEndDate()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsBetweenLimits()]]
```
     protected  boolean libdatephp\cDateStrategy::IsBetweenLimits()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsCelebrity()]]
```
     public  static  boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsEventDate()]]
```
     public  boolean libdatephp\cDateStrategy::IsEventDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsHoliday()]]
```
     public  boolean libdatephp\cDateStrategy::IsHoliday($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsHolidayOrCelebrity()]]
```
     public  boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsOverflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsOverflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsUnderflow()]]
```
     protected  boolean libdatephp\cDateStrategy::IsUnderflow()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::IsValid()]]
```
     public  abstract  boolean libdatephp\cDateStrategy::IsValid()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::MoveDateIfNecessary()]]
```
     public  \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::Reset()]]
```
     public  mixed libdatephp\cDateStrategy::Reset()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ResetCelebrities()]]
```
     public  static  mixed libdatephp\cDateStrategy::ResetCelebrities()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::ResetHolidays()]]
```
     public  mixed libdatephp\cDateStrategy::ResetHolidays()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetApr()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetApr($set)
```
    

- [[cDateStrategyMonthly::SetAug()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetAug($set)
```
    

- [[cDateStrategyMonthly::SetDay01()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay01($set)
```
    

- [[cDateStrategyMonthly::SetDay02()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay02($set)
```
    

- [[cDateStrategyMonthly::SetDay03()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay03($set)
```
    

- [[cDateStrategyMonthly::SetDay04()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay04($set)
```
    

- [[cDateStrategyMonthly::SetDay05()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay05($set)
```
    

- [[cDateStrategyMonthly::SetDay06()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay06($set)
```
    

- [[cDateStrategyMonthly::SetDay07()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay07($set)
```
    

- [[cDateStrategyMonthly::SetDay08()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay08($set)
```
    

- [[cDateStrategyMonthly::SetDay09()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay09($set)
```
    

- [[cDateStrategyMonthly::SetDay10()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay10($set)
```
    

- [[cDateStrategyMonthly::SetDay11()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay11($set)
```
    

- [[cDateStrategyMonthly::SetDay12()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay12($set)
```
    

- [[cDateStrategyMonthly::SetDay13()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay13($set)
```
    

- [[cDateStrategyMonthly::SetDay14()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay14($set)
```
    

- [[cDateStrategyMonthly::SetDay15()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay15($set)
```
    

- [[cDateStrategyMonthly::SetDay16()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay16($set)
```
    

- [[cDateStrategyMonthly::SetDay17()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay17($set)
```
    

- [[cDateStrategyMonthly::SetDay18()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay18($set)
```
    

- [[cDateStrategyMonthly::SetDay19()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay19($set)
```
    

- [[cDateStrategyMonthly::SetDay20()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay20($set)
```
    

- [[cDateStrategyMonthly::SetDay21()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay21($set)
```
    

- [[cDateStrategyMonthly::SetDay22()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay22($set)
```
    

- [[cDateStrategyMonthly::SetDay23()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay23($set)
```
    

- [[cDateStrategyMonthly::SetDay24()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay24($set)
```
    

- [[cDateStrategyMonthly::SetDay25()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay25($set)
```
    

- [[cDateStrategyMonthly::SetDay26()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay26($set)
```
    

- [[cDateStrategyMonthly::SetDay27()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay27($set)
```
    

- [[cDateStrategyMonthly::SetDay28()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay28($set)
```
    

- [[cDateStrategyMonthly::SetDay29()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay29($set)
```
    

- [[cDateStrategyMonthly::SetDay30()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay30($set)
```
    

- [[cDateStrategyMonthly::SetDay31()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDay31($set)
```
    

- [[cDateStrategyMonthly::SetDec()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetDec($set)
```
    

- [[cDateStrategyMonthly::SetEndDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetEndDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetFeb()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetFeb($set)
```
    

- [[cDateStrategyMonthly::SetJan()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJan($set)
```
    

- [[cDateStrategyMonthly::SetJul()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJul($set)
```
    

- [[cDateStrategyMonthly::SetJun()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetJun($set)
```
    

- [[cDateStrategyMonthly::SetLanguage()]]
```
     public  mixed libdatephp\cDateStrategy::SetLanguage($language)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetMar()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetMar($set)
```
    

- [[cDateStrategyMonthly::SetMay()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetMay($set)
```
    

- [[cDateStrategyMonthly::SetNov()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetNov($set)
```
    

- [[cDateStrategyMonthly::SetOct()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetOct($set)
```
    

- [[cDateStrategyMonthly::SetSep()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::SetSep($set)
```
    

- [[cDateStrategyMonthly::SetSpecialDaysFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStartDate()]]
```
     public  mixed libdatephp\cDateStrategy::SetStartDate($obj_date)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStartEndDatesFromForm()]]
```
     protected  mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyCelebrity()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyHoliday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategyImpossible()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategySaturday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::SetStrategySunday()]]
```
     public  mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::__construct()]]
```
     public  \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::cDateStrategyMonthly()]]
```
     public  mixed libdatephp\cDateStrategyMonthly::cDateStrategyMonthly($str)
```
    

- [[cDateStrategyMonthly::doPrint()]]
```
     private  mixed libdatephp\cDateStrategy::doPrint()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)


- [[cDateStrategyMonthly::id2msg()]]
```
     protected  string libdatephp\cDateStrategy::id2msg()
```
    * This method is defined by array(1) {
  [0] =>
  string(52) "[libdatephp\cDateStrategy](libdatephp-cDateStrategy)"
}
[libdatephp\cDateStrategy](libdatephp-cDateStrategy)

