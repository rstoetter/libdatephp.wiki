libdatephp\cDateStrategy
===============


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
- GetFollower( )
- GetFirstDate( )
- FromString( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays


constants of class cDateStrategy
----------



- [[cDateStrategy::DIRECTION_BACKWARD]]

   const DIRECTION_BACKWARD = 1


- [[cDateStrategy::DIRECTION_FORWARD]]

   const DIRECTION_FORWARD = 0


- [[cDateStrategy::STRATEGY_DIRECTION_ABOLISH]]

   const STRATEGY_DIRECTION_ABOLISH = 3


- [[cDateStrategy::STRATEGY_DIRECTION_BACKWARD]]

   const STRATEGY_DIRECTION_BACKWARD = 2


- [[cDateStrategy::STRATEGY_DIRECTION_FORWARD]]

   const STRATEGY_DIRECTION_FORWARD = 1


- [[cDateStrategy::STRATEGY_DIRECTION_LEAVE]]

   const STRATEGY_DIRECTION_LEAVE = 0



properties of class cDateStrategy
----------



- [[cDateStrategy::$m_a_celebrities]]

  static   public  $m_a_celebrities = array()


- [[cDateStrategy::$m_a_holidays]]

   public  $m_a_holidays = array()


- [[cDateStrategy::$m_directionOnCelebrity]]

   protected  $m_directionOnCelebrity = self::STRATEGY_DIRECTION_LEAVE


- [[cDateStrategy::$m_directionOnHoliday]]

   protected  $m_directionOnHoliday = self::STRATEGY_DIRECTION_LEAVE


- [[cDateStrategy::$m_directionOnImpossible]]

   protected  $m_directionOnImpossible = self::STRATEGY_DIRECTION_FORWARD


- [[cDateStrategy::$m_directionOnSaturday]]

   protected  $m_directionOnSaturday = self::STRATEGY_DIRECTION_LEAVE


- [[cDateStrategy::$m_directionOnSunday]]

   protected  $m_directionOnSunday = self::STRATEGY_DIRECTION_LEAVE


- [[cDateStrategy::$m_end_date]]

   protected  $m_end_date = null


- [[cDateStrategy::$m_language]]

  static   protected  $m_language = "en_en"


- [[cDateStrategy::$m_start_date]]

   protected  $m_start_date



methods of class cDateStrategy
-------


- [[cDateStrategy::AddCelebrity()]]

 public  static   mixed libdatephp\cDateStrategy::AddCelebrity($obj_date)


- [[cDateStrategy::AddHoliday()]]

 public   mixed libdatephp\cDateStrategy::AddHoliday($obj_date)


- [[cDateStrategy::AsString()]]

 public  abstract   string libdatephp\cDateStrategy::AsString()


- [[cDateStrategy::FillForm()]]

 public   mixed libdatephp\cDateStrategy::FillForm()


- [[cDateStrategy::FromForm()]]

 public   mixed libdatephp\cDateStrategy::FromForm()


- [[cDateStrategy::FromString()]]

 public  abstract   mixed libdatephp\cDateStrategy::FromString(string $str)


- [[cDateStrategy::GetEndDate()]]

 public   \libdatephp\cDate libdatephp\cDateStrategy::GetEndDate()


- [[cDateStrategy::GetFirstDate()]]

 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetFirstDate()


- [[cDateStrategy::GetFollower()]]

 public  abstract   \libdatephp\cDate libdatephp\cDateStrategy::GetFollower(\libdatephp\cDate $obj_date, $direction)


- [[cDateStrategy::GetNextEventDate()]]

 public   \libdatephp\cDate|null libdatephp\cDateStrategy::GetNextEventDate($obj_date_start, $is_first_date)


- [[cDateStrategy::GetPredecessor()]]

 public   \libdatephp\cDate libdatephp\cDateStrategy::GetPredecessor(\libdatephp\cDate $obj_date)


- [[cDateStrategy::GetStartDate()]]

 public   \libdatephp\cDate libdatephp\cDateStrategy::GetStartDate()


- [[cDateStrategy::GetStrategyCelebrity()]]

 public   integer libdatephp\cDateStrategy::GetStrategyCelebrity()


- [[cDateStrategy::GetStrategyHoliday()]]

 public   integer libdatephp\cDateStrategy::GetStrategyHoliday()


- [[cDateStrategy::GetStrategyImpossible()]]

 public   integer libdatephp\cDateStrategy::GetStrategyImpossible()


- [[cDateStrategy::GetStrategySaturday()]]

 public   integer libdatephp\cDateStrategy::GetStrategySaturday()


- [[cDateStrategy::GetStrategySunday()]]

 public   integer libdatephp\cDateStrategy::GetStrategySunday()


- [[cDateStrategy::HasEndDate()]]

 public   boolean libdatephp\cDateStrategy::HasEndDate()


- [[cDateStrategy::IsCelebrity()]]

 public  static   boolean libdatephp\cDateStrategy::IsCelebrity($obj_date)


- [[cDateStrategy::IsEventDate()]]

 public   boolean libdatephp\cDateStrategy::IsEventDate($obj_date)


- [[cDateStrategy::IsHoliday()]]

 public   boolean libdatephp\cDateStrategy::IsHoliday($obj_date)


- [[cDateStrategy::IsHolidayOrCelebrity()]]

 public   boolean libdatephp\cDateStrategy::IsHolidayOrCelebrity($obj_date)


- [[cDateStrategy::IsOverflow()]]

 protected   boolean libdatephp\cDateStrategy::IsOverflow($dt)


- [[cDateStrategy::IsUnderflow()]]

 protected   boolean libdatephp\cDateStrategy::IsUnderflow($dt)


- [[cDateStrategy::IsValid()]]

 public  abstract   boolean libdatephp\cDateStrategy::IsValid()


- [[cDateStrategy::MoveDateIfNecessary()]]

 public   \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)


- [[cDateStrategy::Reset()]]

 public   mixed libdatephp\cDateStrategy::Reset()


- [[cDateStrategy::ResetCelebrities()]]

 public  static   mixed libdatephp\cDateStrategy::ResetCelebrities()


- [[cDateStrategy::ResetHolidays()]]

 public   mixed libdatephp\cDateStrategy::ResetHolidays()


- [[cDateStrategy::SetEndDate()]]

 public   mixed libdatephp\cDateStrategy::SetEndDate($obj_date)


- [[cDateStrategy::SetLanguage()]]

 public   mixed libdatephp\cDateStrategy::SetLanguage($language)


- [[cDateStrategy::SetSpecialDaysFromForm()]]

 protected   mixed libdatephp\cDateStrategy::SetSpecialDaysFromForm()


- [[cDateStrategy::SetStartDate()]]

 public   mixed libdatephp\cDateStrategy::SetStartDate($obj_date)


- [[cDateStrategy::SetStartEndDatesFromForm()]]

 protected   mixed libdatephp\cDateStrategy::SetStartEndDatesFromForm()


- [[cDateStrategy::SetStrategyCelebrity()]]

 public   mixed libdatephp\cDateStrategy::SetStrategyCelebrity(integer $direction)


- [[cDateStrategy::SetStrategyHoliday()]]

 public   mixed libdatephp\cDateStrategy::SetStrategyHoliday(integer $direction)


- [[cDateStrategy::SetStrategyImpossible()]]

 public   mixed libdatephp\cDateStrategy::SetStrategyImpossible(integer $direction)


- [[cDateStrategy::SetStrategySaturday()]]

 public   mixed libdatephp\cDateStrategy::SetStrategySaturday(integer $direction)


- [[cDateStrategy::SetStrategySunday()]]

 public   mixed libdatephp\cDateStrategy::SetStrategySunday(integer $direction)


- [[cDateStrategy::__construct()]]

 public   \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)


- [[cDateStrategy::id2msg()]]

 protected   string libdatephp\cDateStrategy::id2msg($id)

