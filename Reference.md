# Reference of the library libdatephp

## namespace

- The namespace of the library libdatephp is **libdatephp**.

## overview

- The library consists of several classes, which are sharing the namespace libdatephp:
  - The class **[cDate](libdatephp-cDate.md)** manages a single Gregorian date
  - The class **[cDateISO](libdatephp-cDateISO.md)** manages a single ISO date
  - The class **[cDateStrategy](libdatephp-cDateStrategy.md)** calculates recurring dates
  - The class **[cDateStrategyDaily](libdatephp-cDateStrategyDaily.md)** calculates daily recurring dates
  - The class **[cDateStrategyDailyFixed](libdatephp-cDateStrategyDailyFixed.md)** calculates fix dates
  - The class **[cDateStrategyMonthly](libdatephp-cDateStrategyMonthly.md)** calculates monthly recurring dates
  - The class **[cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed.md)** calculates recurring
  - The class **[cDateStrategyNoInterval](libdatephp-cDateStrategyNoInterval.md)** calculates irregular days in a year
  - The class **[cDateStrategySimpleDate](libdatephp-cDateStrategySimpleDate.md)** manages simple dates
  - The class **[cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval.md)** calculates dates, which are recurring after a fix number of days
  - The class **[cDateStrategyWeekly](libdatephp-cDateStrategyWeekly.md)** calculates weekly recurring dates
  - The class **[cDateTime](libdatephp-cDateTime.md)** manages a single datetime value (a timestamp)
  - The class **[cPeriod](libdatephp-cPeriod.md)** manages a period of time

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
