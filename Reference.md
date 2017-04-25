# Reference of the library libdatephp

## namespace

- The namespace of the library libdatephp is **libdatephp**.

## overview

- The library consists of several classes:
  - The class **[cDate](#the-class-cdate)** manages a single date value
  - The class **[cDateStrategy](#the-class-cdatestrategy)** calculates recurring dates
  - The class **[cDateStrategyDaily](#the-class-cdatestrategydaily)** calculates daily recurring dates
  - The class **[cDateStrategyDailyFixed](#the-class-cdatestrategydailyfixed)** calculates fix dates
  - The class **[cDateStrategyMonthly](#the-class-cdatestrategymonthly)** calculates monthly recurring dates
  - The class **[cDateStrategyMonthlyFixed](#the-class-cdatestrategymonthlyfixed)** calculates recurring
  - The class **[cDateStrategyNoInterval](#the-class-cdatestrategynointerval)** calculates irregular days in a year
  - The class **[cDateStrategySimpleDate](#the-class-cdatestrategysimpledate)** manages simple dates
  - The class **[cDateStrategySimpleInterval](#the-class-cdatestrategysimpleinterval)** calculates dates, which are recurring after a fix number of days
  - The class **[cDateStrategyWeekly](#the-class-cdatestrategyweekly)** calculates weekly recurring dates
  - The class **[cDateTime](#the-class-cdatetime)** manages a single datetime value (a timestamp)
  - The class **[cPeriod](#the-class-cperiod)** manages a period of time

_____

## The API documentation

- If you want to use the classes in your projects, then use the user reference: [[ApiIndex]]
- If you want to help to maintain the classes in your projects, then use the developer reference: [[DevApiIndex]]

_____

## The functional groups of the classes

### Functional Groups of the class cDate<a name="functional-cperiod"></a>

##### constructing new cDate objects

  [[cDate::__construct()]]

#### moving on the time line

  [[cDate::AddDays()]] [[cDate::AddMonths()]]  [[cDate::AddWeeks()]]   [[cDate::AddYears()]]   [[cDate::Dec()]]  [[cDate::Inc()]][[cDate::SeekWeekday()]]  [[cDate::Skip()]]

#### string representations

  [[cDate::AsAMPM()]]   [[cDate::AsDMY()]]   [[cDate::AsDMY0()]]   [[cDate::AsISO8601()]]   [[cDate::AsMDY()]]
  [[cDate::AsMDY0()]]  [[cDate::AsRFC2822()]]  [[cDate::AsSQL()]]  [[cDate::AsSwatch()]]  [[cDate::AsTimeStamp()]]
  [[cDate::AsUTC()]]  [[cDate::As_ampm()]]   [[cDate::C_Month_Long_DE()]]  [[cDate::C_Month_Long_EN()]]  [[cDate::C_Month_Short_DE()]]
  [[cDate::C_Month_Short_EN()]]  [[cDate::C_Weekday_Long_DE()]]  [[cDate::C_Weekday_Long_EN()]]  [[cDate::C_Weekday_Short_DE()]]
  [[cDate::C_Weekday_Short_EN()]]

#### working with weeks:
  [[cDate::BOW()]]  [[cDate::DOW()]]  [[cDate::EOW()]]  [[cDate::GoBOW()]]  [[cDate::GoEOW()]]  [[cDate::LOW()]]  [[cDate::NOW()]]

#### working with months:
  [[cDate::BOM()]]   [[cDate::DOM()]]  [[cDate::EOM()]]  [[cDate::GoBOM()]]  [[cDate::GoEOM()]]  [[cDate::LOM()]]  [[cDate::WOM()]]

#### working with quarters:
  [[cDate::BOQ()]]  [[cDate::DOQ()]]  [[cDate::EOQ()]]  [[cDate::GoBOQ()]]  [[cDate::GoEOQ()]]  [[cDate::LOQ()]]  [[cDate::NOQ()]]  [[cDate::Quarter()]]

#### working with years:
  [[cDate::BOY()]]  [[cDate::DOY()]]  [[cDate::EOY()]]  [[cDate::GoBOY()]]  [[cDate::GoEOY()]]  [[cDate::LOY()]]  [[cDate::WOY()]]

#### the managed date

  [[cDate::Day()]]  [[cDate::Day0()]]  [[cDate::Month()]]  [[cDate::Month0()]]  [[cDate::TimeStamp()]] [[cDate::Weekday()]] [[cDate::Year()]]


#### setting the date and it's components

  [[cDate::FromDMY()]]  [[cDate::FromDate()]]  [[cDate::FromMDY()]]  [[cDate::FromSQL()]]  [[cDate::FromTimestamp()]]  [[cDate::SetDate()]]
  [[cDate::SetDay()]]  [[cDate::SetMonth()]]  [[cDate::SetTimeStamp()]]  [[cDate::SetToday()]]  [[cDate::SetYear()]]

#### where is the date ?

  [[cDate::InApril()]]  [[cDate::InAugust()]]  [[cDate::InDecember()]]  [[cDate::InFebruary()]]  [[cDate::InJanuary()]]
  [[cDate::InJuly()]]  [[cDate::InJune()]]  [[cDate::InMarch()]]  [[cDate::InMay()]]  [[cDate::InNovember()]]  [[cDate::InOctober()]]
  [[cDate::InSeptember()]]  [[cDate::IsFriday()]]  [[cDate::IsMonday()]]  [[cDate::IsSaturday()]] [[cDate::IsSunday()]]
  [[cDate::IsThursday()]]  [[cDate::IsTuesday()]]  [[cDate::IsWednesday()]]

#### special

  [[cDate::IsDST()]]  [[cDate::IsLeapyear()]]  [[cDate::IsSommerzeit()]]

#### Weekday and weekend
  [[cDate::IsWeekday()]]  [[cDate::IsWeekend()]]  [[cDate::SeekWeekday()]]

#### serialization

  [[cDate::PrintOn()]]  [[cDate::ScanFrom()]]

##### comparing cDate values

  [[cDate::eq()]]  [[cDate::ge()]]  [[cDate::gt()]]  [[cDate::le()]]  [[cDate::lt()]]


_____

### Functional Groups of the class cPeriod<a name="functional-cperiod"></a>

##### Constructing new cPeriod objects

  [[cPeriod::__construct()]]

#### The cPeriod data type and it's components

  [[cPeriod::GetFirst()]]  [[cPeriod::GetLast()]]  [[cPeriod::GetLen()]]  [[cPeriod::GetN()]]

#### String representation

  [[cPeriod::AsString()]]

#### setting the dates

  [[cPeriod::Set()]]  [[cPeriod::SetFirst()]]  [[cPeriod::SetLast()]]  [[cPeriod::SetLen()]]  [[cPeriod::SetToday()]]


#### Moving on the time line

  [[cPeriod::AddMonths()]]  [[cPeriod::AddWeeks()]]  [[cPeriod::AddYears()]]  [[cPeriod::Dec()]]  [[cPeriod::Inc()]]  [[cPeriod::Skip()]]

#### Comparision

  [[cPeriod::Contains()]]  [[cPeriod::EndsAfter()]]  [[cPeriod::EndsBefore()]]  [[cPeriod::Overlaps()]]  [[cPeriod::SameEnd()]]  [[cPeriod::SameStart()]]  [[cPeriod::StartsAfter()]]  [[cPeriod::StartsBefore()]]

#### Executing user defined functions

  [[cPeriod::ForEachDate()]]  [[cPeriod::ForEachWeekday()]]

#### Working with days

  [[cPeriod::NthDay()]]  [[cPeriod::JustOneDay()]]

#### Working with Weeks

  [[cPeriod::GoBOW()]]  [[cPeriod::GoEOW()]]  [[cPeriod::NthWeek()]]  [[cPeriod::PassedWeeks()]]

#### Working with Months

  [[cPeriod::GoBOM()]]  [[cPeriod::GoEOM()]]  [[cPeriod::NthMonth()]] [[cPeriod::PassedMonths()]]

#### Working with Quarters

  [[cPeriod::GoBOQ()]]  [[cPeriod::GoEOQ()]]  [[cPeriod::NthQuarter()]]  [[cPeriod::PassedQuarters()]]

#### Working with Years

  [[cPeriod::GoBOY()]]  [[cPeriod::GoEOY()]]  [[cPeriod::NthYear()]]  [[cPeriod::PassedYears()]]

#### Adjusting

  [[cPeriod::Adjust()]]

  [[cPeriod::GetDiff()]]

#### Weekdays

  [[cPeriod::GetWeekdayCount()]]

#### The state of the cPeriod

  [[cPeriod::IsValid()]]

#### serialization

  [[cPeriod::PrintOn()]]  [[cPeriod::ScanFrom()]]

_____

## The class cDate<a name="the-class-cdate"></a>

  [[cDate::AddDays()]]

  [[cDate::AddMonths()]]

  [[cDate::AddWeeks()]]

  [[cDate::AddYears()]]

  [[cDate::AsAMPM()]]

  [[cDate::AsDMY()]]

  [[cDate::AsDMY0()]]

  [[cDate::AsISO8601()]]

  [[cDate::AsMDY()]]

  [[cDate::AsMDY0()]]

  [[cDate::AsRFC2822()]]

  [[cDate::AsSQL()]]

  [[cDate::AsSwatch()]]

  [[cDate::AsTimeStamp()]]

  [[cDate::AsUTC()]]

  [[cDate::As_ampm()]]

  [[cDate::BOM()]]

  [[cDate::BOQ()]]

  [[cDate::BOW()]]

  [[cDate::BOY()]]

  [[cDate::C_Month_Long_DE()]]

  [[cDate::C_Month_Long_EN()]]

  [[cDate::C_Month_Short_DE()]]

  [[cDate::C_Month_Short_EN()]]

  [[cDate::C_Weekday_Long_DE()]]

  [[cDate::C_Weekday_Long_EN()]]

  [[cDate::C_Weekday_Short_DE()]]

  [[cDate::C_Weekday_Short_EN()]]

  [[cDate::DOM()]]

  [[cDate::DOQ()]]

  [[cDate::DOW()]]

  [[cDate::DOY()]]

  [[cDate::Day()]]

  [[cDate::Day0()]]

  [[cDate::Dec()]]

  [[cDate::EOM()]]

  [[cDate::EOQ()]]

  [[cDate::EOW()]]

  [[cDate::EOY()]]

  [[cDate::FromDMY()]]

  [[cDate::FromDate()]]

  [[cDate::FromMDY()]]

  [[cDate::FromSQL()]]

  [[cDate::FromTimestamp()]]

  [[cDate::GoBOM()]]

  [[cDate::GoBOQ()]]

  [[cDate::GoBOW()]]

  [[cDate::GoBOY()]]

  [[cDate::GoEOM()]]

  [[cDate::GoEOQ()]]

  [[cDate::GoEOW()]]

  [[cDate::GoEOY()]]

  [[cDate::InApril()]]

  [[cDate::InAugust()]]

  [[cDate::InDecember()]]

  [[cDate::InFebruary()]]

  [[cDate::InJanuary()]]

  [[cDate::InJuly()]]

  [[cDate::InJune()]]

  [[cDate::InMarch()]]

  [[cDate::InMay()]]

  [[cDate::InNovember()]]

  [[cDate::InOctober()]]

  [[cDate::InSeptember()]]

  [[cDate::Inc()]]

  [[cDate::IsDST()]]

  [[cDate::IsFriday()]]

  [[cDate::IsLeapyear()]]

  [[cDate::IsMonday()]]

  [[cDate::IsSaturday()]]

  [[cDate::IsSommerzeit()]]

  [[cDate::IsSunday()]]

  [[cDate::IsThursday()]]

  [[cDate::IsTuesday()]]

  [[cDate::IsWednesday()]]

  [[cDate::IsWeekday()]]

  [[cDate::IsWeekend()]]

  [[cDate::LOM()]]

  [[cDate::LOQ()]]

  [[cDate::LOW()]]

  [[cDate::LOY()]]

  [[cDate::Month()]]

  [[cDate::Month0()]]

  [[cDate::NOQ()]]

  [[cDate::NOW()]]

  [[cDate::PrintOn()]]

  [[cDate::Quarter()]]

  [[cDate::ScanFrom()]]

  [[cDate::SeekWeekday()]]

  [[cDate::SetDate()]]

  [[cDate::SetDay()]]

  [[cDate::SetMonth()]]

  [[cDate::SetTimeStamp()]]

  [[cDate::SetToday()]]

  [[cDate::SetYear()]]

  [[cDate::Skip()]]

  [[cDate::TimeStamp()]]

  [[cDate::WOM()]]

  [[cDate::WOY()]]

  [[cDate::Weekday()]]

  [[cDate::Year()]]

  [[cDate::__construct()]]

  [[cDate::eq()]]

  [[cDate::ge()]]

  [[cDate::gt()]]

  [[cDate::le()]]

  [[cDate::lt()]]

_____

## The class **cDateStrategy**<a name="the-class-cdatestrategy"></a>
  [[cDateStrategy]]

  [[cDateStrategy::__construct()]]

  [[cDateStrategy::AddCelebrity()]]

  [[cDateStrategy::AddHoliday()]]

  [[cDateStrategy::AsString()]]

  [[cDateStrategy::FillForm()]]

  [[cDateStrategy::FromForm()]]

  [[cDateStrategy::FromString()]]

  [[cDateStrategy::GetEndDate()]]

  [[cDateStrategy::GetFirstDate()]]

  [[cDateStrategy::GetFollower()]]

  [[cDateStrategy::GetNextEventDate()]]

  [[cDateStrategy::GetPredecessor()]]

  [[cDateStrategy::GetStartDate()]]

  [[cDateStrategy::GetStrategyCelebrity()]]

  [[cDateStrategy::GetStrategyHoliday()]]

  [[cDateStrategy::GetStrategyImpossible()]]

  [[cDateStrategy::GetStrategySaturday()]]

  [[cDateStrategy::GetStrategySunday()]]

  [[cDateStrategy::HasEndDate()]]

  [[cDateStrategy::IsCelebrity()]]

  [[cDateStrategy::IsEventDate()]]

  [[cDateStrategy::IsHoliday()]]

  [[cDateStrategy::IsHolidayOrCelebrity()]]

  [[cDateStrategy::IsValid()]]

  [[cDateStrategy::MoveDateIfNecessary()]]

  [[cDateStrategy::Reset()]]

  [[cDateStrategy::ResetCelebrities()]]

  [[cDateStrategy::ResetHolidays()]]

  [[cDateStrategy::SetEndDate()]]

  [[cDateStrategy::SetLanguage()]]

  [[cDateStrategy::SetStartDate()]]

  [[cDateStrategy::SetStrategyCelebrity()]]

  [[cDateStrategy::SetStrategyHoliday()]]

  [[cDateStrategy::SetStrategyImpossible()]]

  [[cDateStrategy::SetStrategySaturday()]]

  [[cDateStrategy::SetStrategySunday()]]

_____

## The class **cDateStrategyDaily**<a name="the-class-cdatestrategydaily"></a>

  [[Example-cDateStrategyDaily]]

  [[cDateStrategyDaily::AsString()]]

  [[cDateStrategyDaily::FillForm()]]

  [[cDateStrategyDaily::FromForm()]]

  [[cDateStrategyDaily::FromString()]]

  [[cDateStrategyDaily::GetFirstDate()]]

  [[cDateStrategyDaily::GetFollower()]]

  [[cDateStrategyDaily::IsValid()]]

  [[cDateStrategyDaily::Reset()]]

  [[cDateStrategyDaily::__construct()]]

_____

## The class **cDateStrategyDailyFixed**<a name="the-class-cdatestrategydailyfixed"></a>

  [[cDateStrategyDailyFixed::AsString()]]

  [[cDateStrategyDailyFixed::FillForm()]]

  [[cDateStrategyDailyFixed::FromForm()]]

  [[cDateStrategyDailyFixed::FromString()]]

  [[cDateStrategyDailyFixed::GetDayNumber()]]

  [[cDateStrategyDailyFixed::GetFirstDate()]]

  [[cDateStrategyDailyFixed::GetFollower()]]

  [[cDateStrategyDailyFixed::GetNextTerminDate()]]

  [[cDateStrategyDailyFixed::GetPeriodType()]]

  [[cDateStrategyDailyFixed::IsValid()]]

  [[cDateStrategyDailyFixed::Reset()]]

  [[cDateStrategyDailyFixed::SetDayNumber()]]

  [[cDateStrategyDailyFixed::SetPeriodType()]]

  [[cDateStrategyDailyFixed::__construct()]]

_____

## The class **cDateStrategyMonthly**<a name="the-class-cdatestrategymonthly"></a>

  [[cDateStrategyMonthly::AsString()]]

  [[cDateStrategyMonthly::CalculateExceptions()]]

  [[cDateStrategyMonthly::FillForm()]]

  [[cDateStrategyMonthly::FromForm()]]

  [[cDateStrategyMonthly::FromString()]]

  [[cDateStrategyMonthly::GetFirstDate()]]

  [[cDateStrategyMonthly::GetFollower()]]

  [[cDateStrategyMonthly::GetNextTerminDate()]]

  [[cDateStrategyMonthly::IsValid()]]

  [[cDateStrategyMonthly::Reset()]]

  [[cDateStrategyMonthly::SetApr()]]

  [[cDateStrategyMonthly::SetAug()]]

  [[cDateStrategyMonthly::SetDay01()]]

  [[cDateStrategyMonthly::SetDay02()]]

  [[cDateStrategyMonthly::SetDay03()]]

  [[cDateStrategyMonthly::SetDay04()]]

  [[cDateStrategyMonthly::SetDay05()]]

  [[cDateStrategyMonthly::SetDay06()]]

  [[cDateStrategyMonthly::SetDay07()]]

  [[cDateStrategyMonthly::SetDay08()]]

  [[cDateStrategyMonthly::SetDay09()]]

  [[cDateStrategyMonthly::SetDay10()]]

  [[cDateStrategyMonthly::SetDay11()]]

  [[cDateStrategyMonthly::SetDay12()]]

  [[cDateStrategyMonthly::SetDay13()]]

  [[cDateStrategyMonthly::SetDay14()]]

  [[cDateStrategyMonthly::SetDay15()]]

  [[cDateStrategyMonthly::SetDay16()]]

  [[cDateStrategyMonthly::SetDay17()]]

  [[cDateStrategyMonthly::SetDay18()]]

  [[cDateStrategyMonthly::SetDay19()]]

  [[cDateStrategyMonthly::SetDay20()]]

  [[cDateStrategyMonthly::SetDay21()]]

  [[cDateStrategyMonthly::SetDay22()]]

  [[cDateStrategyMonthly::SetDay23()]]

  [[cDateStrategyMonthly::SetDay24()]]

  [[cDateStrategyMonthly::SetDay25()]]

  [[cDateStrategyMonthly::SetDay26()]]

  [[cDateStrategyMonthly::SetDay27()]]

  [[cDateStrategyMonthly::SetDay28()]]

  [[cDateStrategyMonthly::SetDay29()]]

  [[cDateStrategyMonthly::SetDay30()]]

  [[cDateStrategyMonthly::SetDay31()]]

  [[cDateStrategyMonthly::SetDec()]]

  [[cDateStrategyMonthly::SetFeb()]]

  [[cDateStrategyMonthly::SetJan()]]

  [[cDateStrategyMonthly::SetJul()]]

  [[cDateStrategyMonthly::SetJun()]]

  [[cDateStrategyMonthly::SetMar()]]

  [[cDateStrategyMonthly::SetMay()]]

  [[cDateStrategyMonthly::SetNov()]]

  [[cDateStrategyMonthly::SetOct()]]

  [[cDateStrategyMonthly::SetSep()]]

  [[cDateStrategyMonthly::__construct()]]

_____

## The class cDateStrategyMonthlyFixed<a name="the-class-cdatestrategymonthlyfixed"></a>

  [[cDateStrategyMonthlyFixed::AsString()]]

  [[cDateStrategyMonthlyFixed::FillForm()]]

  [[cDateStrategyMonthlyFixed::FromForm()]]

  [[cDateStrategyMonthlyFixed::FromString()]]

  [[cDateStrategyMonthlyFixed::GetFirstDate()]]

  [[cDateStrategyMonthlyFixed::GetFollower()]]

  [[cDateStrategyMonthlyFixed::GetFriday()]]

  [[cDateStrategyMonthlyFixed::GetLatestDayNumber()]]

  [[cDateStrategyMonthlyFixed::GetMonday()]]

  [[cDateStrategyMonthlyFixed::GetOnFifth()]]

  [[cDateStrategyMonthlyFixed::GetOnFirst()]]

  [[cDateStrategyMonthlyFixed::GetOnFourth()]]

  [[cDateStrategyMonthlyFixed::GetOnLast()]]

  [[cDateStrategyMonthlyFixed::GetOnSecond()]]

  [[cDateStrategyMonthlyFixed::GetOnThird()]]

  [[cDateStrategyMonthlyFixed::GetSaturday()]]

  [[cDateStrategyMonthlyFixed::GetSunday()]]

  [[cDateStrategyMonthlyFixed::GetThursday()]]

  [[cDateStrategyMonthlyFixed::GetTuesday()]]

  [[cDateStrategyMonthlyFixed::GetWednesday()]]

  [[cDateStrategyMonthlyFixed::IsValid()]]

  [[cDateStrategyMonthlyFixed::Reset()]]

  [[cDateStrategyMonthlyFixed::ResetWeekNumbers()]]

  [[cDateStrategyMonthlyFixed::ResetWeekdays()]]

  [[cDateStrategyMonthlyFixed::SetFriday()]]

  [[cDateStrategyMonthlyFixed::SetMonday()]]

  [[cDateStrategyMonthlyFixed::SetOnFifth()]]

  [[cDateStrategyMonthlyFixed::SetOnFirst()]]

  [[cDateStrategyMonthlyFixed::SetOnFourth()]]

  [[cDateStrategyMonthlyFixed::SetOnLast()]]

  [[cDateStrategyMonthlyFixed::SetOnSecond()]]

  [[cDateStrategyMonthlyFixed::SetOnThird()]]

  [[cDateStrategyMonthlyFixed::SetSaturday()]]

  [[cDateStrategyMonthlyFixed::SetSunday()]]

  [[cDateStrategyMonthlyFixed::SetThursday()]]

  [[cDateStrategyMonthlyFixed::SetTuesday()]]

  [[cDateStrategyMonthlyFixed::SetWednesday()]]

  [[cDateStrategyMonthlyFixed::__construct()]]

_____

## The class cDateStrategyNoInterval<a name="the-class-cdatestrategynointerval"></a>

  [[cDateStrategyNoInterval::AddDate()]]

  [[cDateStrategyNoInterval::AsString()]]

  [[cDateStrategyNoInterval::ContainsDate()]]

  [[cDateStrategyNoInterval::FillForm()]]

  [[cDateStrategyNoInterval::FromForm()]]

  [[cDateStrategyNoInterval::FromString()]]

  [[cDateStrategyNoInterval::GetFirstDate()]]

  [[cDateStrategyNoInterval::GetFollower()]]

  [[cDateStrategyNoInterval::GetNextDate()]]

  [[cDateStrategyNoInterval::IsDate()]]

  [[cDateStrategyNoInterval::IsValid()]]

  [[cDateStrategyNoInterval::Reset()]]

  [[cDateStrategyNoInterval::__construct()

_____

## The class cDateStrategySimpleDate<a name="the-class-cdatestrategysimpledate"></a>

  [[cDateStrategySimpleDate::AsString()]]

  [[cDateStrategySimpleDate::FillForm()]]

  [[cDateStrategySimpleDate::FromForm()]]

  [[cDateStrategySimpleDate::FromString()]]

  [[cDateStrategySimpleDate::GetDate()]]

  [[cDateStrategySimpleDate::GetFirstDate()]]

  [[cDateStrategySimpleDate::GetFollower()]]

  [[cDateStrategySimpleDate::GetNextTerminDate()]]

  [[cDateStrategySimpleDate::GetPrevTerminDate()]]

  [[cDateStrategySimpleDate::IsTerminDate()]]

  [[cDateStrategySimpleDate::IsValid()]]

  [[cDateStrategySimpleDate::Reset()]]

  [[cDateStrategySimpleDate::SetDate()]]

  [[cDateStrategySimpleDate::__construct()]]

_____

  ## The class cDateStrategySimpleInterval<a name="the-class-cdatestrategysimpleinterval"></a>

  [[cDateStrategySimpleInterval::AsString()]]

  [[cDateStrategySimpleInterval::FillForm()]]

  [[cDateStrategySimpleInterval::FromForm()]]

  [[cDateStrategySimpleInterval::FromString()]]

  [[cDateStrategySimpleInterval::GetFirstDate()]]

  [[cDateStrategySimpleInterval::GetFollower()]]

  [[cDateStrategySimpleInterval::GetPeriodLen()]]

  [[cDateStrategySimpleInterval::IsValid()]]

  [[cDateStrategySimpleInterval::Reset()]]

  [[cDateStrategySimpleInterval::SetPeriodLen()]]

  [[cDateStrategySimpleInterval::__construct()]]

_____

## The class cDateStrategyWeekly<a name="the-class-cdatestrategyweekly"></a>

  [[cDateStrategyWeekly::AsString()]]

  [[cDateStrategyWeekly::FillForm()]]

  [[cDateStrategyWeekly::FromForm()]]

  [[cDateStrategyWeekly::FromString()]]

  [[cDateStrategyWeekly::GetFirstDate()]]

  [[cDateStrategyWeekly::GetFollower()]]

  [[cDateStrategyWeekly::GetFriday()]]

  [[cDateStrategyWeekly::GetMonday()]]

  [[cDateStrategyWeekly::GetSaturday()]]

  [[cDateStrategyWeekly::GetSunday()]]

  [[cDateStrategyWeekly::GetThursday()]]

  [[cDateStrategyWeekly::GetTuesday()]]

  [[cDateStrategyWeekly::GetWednesday()]]

  [[cDateStrategyWeekly::GetWeeks()]]

  [[cDateStrategyWeekly::IsValid()]]

  [[cDateStrategyWeekly::Reset()]]

  [[cDateStrategyWeekly::SetFriday()]]

  [[cDateStrategyWeekly::SetMonday()]]

  [[cDateStrategyWeekly::SetSaturday()]]

  [[cDateStrategyWeekly::SetSunday()]]

  [[cDateStrategyWeekly::SetThursday()]]

  [[cDateStrategyWeekly::SetTuesday()]]

  [[cDateStrategyWeekly::SetWednesday()]]

  [[cDateStrategyWeekly::SetWeeks()]]

  [[cDateStrategyWeekly::__construct()]]

_____

## The class cDateTime<a name="the-class-cdatetime"></a>

  [[cDateTime::AsDMY()]]

  [[cDateTime::AsMDY()]]

  [[cDateTime::AsSQL()]]

  [[cDateTime::Day()]]

  [[cDateTime::FromAnyString()]]

  [[cDateTime::FromDMY()]]

  [[cDateTime::FromDate()]]

  [[cDateTime::FromDateTime()]]

  [[cDateTime::FromMDY()]]

  [[cDateTime::FromSQL()]]

  [[cDateTime::FromTimestamp()]]

  [[cDateTime::Hour()]]

  [[cDateTime::Minute()]]

  [[cDateTime::Month()]]

  [[cDateTime::Second()]]

  [[cDateTime::SetNow()]]

  [[cDateTime::SkipDays()]]

  [[cDateTime::SkipSeconds()]]

  [[cDateTime::Year()]]

  [[cDateTime::__construct()]]

_____

## The class cPeriod<a name="the-class-cperiod"></a>

  [[cPeriod::AddMonths()]]

  [[cPeriod::AddWeeks()]]

  [[cPeriod::AddYears()]]

  [[cPeriod::Adjust()]]

  [[cPeriod::AsString()]]

  [[cPeriod::Contains()]]

  [[cPeriod::Dec()]]

  [[cPeriod::EndsAfter()]]

  [[cPeriod::EndsBefore()]]

  [[cPeriod::ForEachDate()]]

  [[cPeriod::ForEachWeekday()]]

  [[cPeriod::GetDiff()]]

  [[cPeriod::GetFirst()]]

  [[cPeriod::GetLast()]]

  [[cPeriod::GetLen()]]

  [[cPeriod::GetN()]]

  [[cPeriod::GetWeekdayCount()]]

  [[cPeriod::GoBOM()]]

  [[cPeriod::GoBOQ()]]

  [[cPeriod::GoBOW()]]

  [[cPeriod::GoBOY()]]

  [[cPeriod::GoEOM()]]

  [[cPeriod::GoEOQ()]]

  [[cPeriod::GoEOW()]]

  [[cPeriod::GoEOY()]]

  [[cPeriod::Inc()]]

  [[cPeriod::IsValid()]]

  [[cPeriod::JustOneDay()]]

  [[cPeriod::NthDay()]]

  [[cPeriod::NthMonth()]]

  [[cPeriod::NthQuarter()]]

  [[cPeriod::NthWeek()]]

  [[cPeriod::NthYear()]]

  [[cPeriod::Overlaps()]]

  [[cPeriod::PassedMonths()]]

  [[cPeriod::PassedQuarters()]]

  [[cPeriod::PassedWeeks()]]

  [[cPeriod::PassedYears()]]

  [[cPeriod::PrintOn()]]

  [[cPeriod::SameEnd()]]

  [[cPeriod::SameStart()]]

  [[cPeriod::ScanFrom()]]

  [[cPeriod::Set()]]

  [[cPeriod::SetFirst()]]

  [[cPeriod::SetLast()]]

  [[cPeriod::SetLen()]]

  [[cPeriod::SetToday()]]

  [[cPeriod::Skip()]]

  [[cPeriod::StartsAfter()]]

  [[cPeriod::StartsBefore()]]

  [[cPeriod::__construct()]]

