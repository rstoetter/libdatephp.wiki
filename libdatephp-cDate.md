libdatephp\\cDate
-------


* Class name: cDate
* Namespace: libdatephp



Objects of the class cDate represent single dates in Gregoria calendar style




## constants of class cDate
----------



- [[cDate::DOW_FRIDAY]] 

- [[cDate::DOW_MONDAY]] 

- [[cDate::DOW_SATURDAY]] 

- [[cDate::DOW_SUNDAY]] 

- [[cDate::DOW_THURSDAY]] 

- [[cDate::DOW_TUESDAY]] 

- [[cDate::DOW_WEDNESDAY]] 

- [[cDate::SEEK_BACKWARDS]] 

- [[cDate::SEEK_FORWARD]] 


## properties of class cDate
----------



-   static  [[cDate::$m_month_days]]


-   static  [[cDate::$m_month_days_leap]]


-   [[cDate::$version]]



## methods of class cDate
-------


- [[cDate::AddDays()]]
```
     public  mixed libdatephp\cDate::AddDays(integer $diff)
```
    

- [[cDate::AddMonths()]]
```
     public  mixed libdatephp\cDate::AddMonths(integer $diff)
```
    

- [[cDate::AddWeeks()]]
```
     public  mixed libdatephp\cDate::AddWeeks(integer $diff)
```
    

- [[cDate::AddYears()]]
```
     public  mixed libdatephp\cDate::AddYears(integer $diff)
```
    

- [[cDate::AsAMPM()]]
```
     public  string libdatephp\cDate::AsAMPM()
```
    

- [[cDate::AsDMY()]]
```
     public  string libdatephp\cDate::AsDMY()
```
    

- [[cDate::AsDMY0()]]
```
     public  string libdatephp\cDate::AsDMY0()
```
    

- [[cDate::AsISO8601()]]
```
     public  string libdatephp\cDate::AsISO8601()
```
    

- [[cDate::AsMDY()]]
```
     public  string libdatephp\cDate::AsMDY()
```
    

- [[cDate::AsMDY0()]]
```
     public  string libdatephp\cDate::AsMDY0()
```
    

- [[cDate::AsRFC2822()]]
```
     public  string libdatephp\cDate::AsRFC2822()
```
    

- [[cDate::AsSQL()]]
```
     public  string libdatephp\cDate::AsSQL()
```
    

- [[cDate::AsSwatch()]]
```
     public  string libdatephp\cDate::AsSwatch()
```
    

- [[cDate::AsTimeStamp()]]
```
     public  integer libdatephp\cDate::AsTimeStamp()
```
    

- [[cDate::AsUTC()]]
```
     public  string libdatephp\cDate::AsUTC()
```
    

- [[cDate::As_ampm()]]
```
     public  string libdatephp\cDate::As_ampm()
```
    

- [[cDate::BOM()]]
```
     public  \libdatephp\cDate libdatephp\cDate::BOM()
```
    

- [[cDate::BOQ()]]
```
     public  \libdatephp\cDate libdatephp\cDate::BOQ()
```
    

- [[cDate::BOW()]]
```
     public  \libdatephp\cDate libdatephp\cDate::BOW()
```
    

- [[cDate::BOY()]]
```
     public  \libdatephp\cDate libdatephp\cDate::BOY()
```
    

- [[cDate::C_Month_Long_DE()]]
```
     public  string libdatephp\cDate::C_Month_Long_DE()
```
    

- [[cDate::C_Month_Long_EN()]]
```
     public  string libdatephp\cDate::C_Month_Long_EN()
```
    

- [[cDate::C_Month_Short_DE()]]
```
     public  string libdatephp\cDate::C_Month_Short_DE()
```
    

- [[cDate::C_Month_Short_EN()]]
```
     public  string libdatephp\cDate::C_Month_Short_EN()
```
    

- [[cDate::C_Weekday_Long_DE()]]
```
     public  string libdatephp\cDate::C_Weekday_Long_DE()
```
    

- [[cDate::C_Weekday_Long_EN()]]
```
     public  string libdatephp\cDate::C_Weekday_Long_EN()
```
    

- [[cDate::C_Weekday_Short_DE()]]
```
     public  string libdatephp\cDate::C_Weekday_Short_DE()
```
    

- [[cDate::C_Weekday_Short_EN()]]
```
     public  string libdatephp\cDate::C_Weekday_Short_EN()
```
    

- [[cDate::CheckDate()]]
```
     public  mixed libdatephp\cDate::CheckDate(integer $month, integer $day, integer $year)
```
    

- [[cDate::DOM()]]
```
     public  integer libdatephp\cDate::DOM()
```
    

- [[cDate::DOQ()]]
```
     public  integer libdatephp\cDate::DOQ()
```
    

- [[cDate::DOW()]]
```
     public  integer libdatephp\cDate::DOW()
```
    

- [[cDate::DOY()]]
```
     public  integer libdatephp\cDate::DOY()
```
    

- [[cDate::Day()]]
```
     public  integer libdatephp\cDate::Day()
```
    

- [[cDate::Day0()]]
```
     public  string libdatephp\cDate::Day0()
```
    

- [[cDate::Dec()]]
```
     public  mixed libdatephp\cDate::Dec()
```
    

- [[cDate::EOM()]]
```
     public  \libdatephp\cDate libdatephp\cDate::EOM()
```
    

- [[cDate::EOQ()]]
```
     public  \libdatephp\cDate libdatephp\cDate::EOQ()
```
    

- [[cDate::EOW()]]
```
     public  \libdatephp\cDate libdatephp\cDate::EOW()
```
    

- [[cDate::EOY()]]
```
     public  \libdatephp\cDate libdatephp\cDate::EOY()
```
    

- [[cDate::FromAnyString()]]
```
     public  mixed libdatephp\cDate::FromAnyString(string $str)
```
    

- [[cDate::FromDMY()]]
```
     public  mixed libdatephp\cDate::FromDMY($str)
```
    

- [[cDate::FromDate()]]
```
     public  mixed libdatephp\cDate::FromDate($obj)
```
    

- [[cDate::FromMDY()]]
```
     public  mixed libdatephp\cDate::FromMDY($str)
```
    

- [[cDate::FromSQL()]]
```
     public  mixed libdatephp\cDate::FromSQL($str)
```
    

- [[cDate::FromTimestamp()]]
```
     public  mixed libdatephp\cDate::FromTimestamp($ts)
```
    

- [[cDate::GoBOM()]]
```
     public  mixed libdatephp\cDate::GoBOM()
```
    

- [[cDate::GoBOQ()]]
```
     public  mixed libdatephp\cDate::GoBOQ()
```
    

- [[cDate::GoBOW()]]
```
     public  mixed libdatephp\cDate::GoBOW()
```
    

- [[cDate::GoBOY()]]
```
     public  mixed libdatephp\cDate::GoBOY()
```
    

- [[cDate::GoEOM()]]
```
     public  mixed libdatephp\cDate::GoEOM()
```
    

- [[cDate::GoEOQ()]]
```
     public  mixed libdatephp\cDate::GoEOQ()
```
    

- [[cDate::GoEOW()]]
```
     public  mixed libdatephp\cDate::GoEOW()
```
    

- [[cDate::GoEOY()]]
```
     public  mixed libdatephp\cDate::GoEOY()
```
    

- [[cDate::InApril()]]
```
     public  boolean libdatephp\cDate::InApril()
```
    

- [[cDate::InAugust()]]
```
     public  boolean libdatephp\cDate::InAugust()
```
    

- [[cDate::InDecember()]]
```
     public  boolean libdatephp\cDate::InDecember()
```
    

- [[cDate::InFebruary()]]
```
     public  boolean libdatephp\cDate::InFebruary()
```
    

- [[cDate::InJanuary()]]
```
     public  boolean libdatephp\cDate::InJanuary()
```
    

- [[cDate::InJuly()]]
```
     public  boolean libdatephp\cDate::InJuly()
```
    

- [[cDate::InJune()]]
```
     public  boolean libdatephp\cDate::InJune()
```
    

- [[cDate::InMarch()]]
```
     public  boolean libdatephp\cDate::InMarch()
```
    

- [[cDate::InMay()]]
```
     public  boolean libdatephp\cDate::InMay()
```
    

- [[cDate::InNovember()]]
```
     public  boolean libdatephp\cDate::InNovember()
```
    

- [[cDate::InOctober()]]
```
     public  boolean libdatephp\cDate::InOctober()
```
    

- [[cDate::InSeptember()]]
```
     public  boolean libdatephp\cDate::InSeptember()
```
    

- [[cDate::Inc()]]
```
     public  mixed libdatephp\cDate::Inc()
```
    

- [[cDate::IsCurrentMonth()]]
```
     public  boolean libdatephp\cDate::IsCurrentMonth()
```
    

- [[cDate::IsCurrentYear()]]
```
     public  boolean libdatephp\cDate::IsCurrentYear()
```
    

- [[cDate::IsDST()]]
```
     public  boolean libdatephp\cDate::IsDST()
```
    

- [[cDate::IsFriday()]]
```
     public  boolean libdatephp\cDate::IsFriday()
```
    

- [[cDate::IsFuture()]]
```
     public  boolean libdatephp\cDate::IsFuture()
```
    

- [[cDate::IsLeapYear()]]
```
     public  boolean libdatephp\cDate::IsLeapYear()
```
    

- [[cDate::IsMonday()]]
```
     public  boolean libdatephp\cDate::IsMonday()
```
    

- [[cDate::IsPast()]]
```
     public  boolean libdatephp\cDate::IsPast()
```
    

- [[cDate::IsSaturday()]]
```
     public  boolean libdatephp\cDate::IsSaturday()
```
    

- [[cDate::IsSommerzeit()]]
```
     public  boolean libdatephp\cDate::IsSommerzeit()
```
    

- [[cDate::IsSunday()]]
```
     public  boolean libdatephp\cDate::IsSunday()
```
    

- [[cDate::IsThursday()]]
```
     public  boolean libdatephp\cDate::IsThursday()
```
    

- [[cDate::IsToday()]]
```
     public  boolean libdatephp\cDate::IsToday()
```
    

- [[cDate::IsTomorrow()]]
```
     public  boolean libdatephp\cDate::IsTomorrow()
```
    

- [[cDate::IsTuesday()]]
```
     public  boolean libdatephp\cDate::IsTuesday()
```
    

- [[cDate::IsWednesday()]]
```
     public  boolean libdatephp\cDate::IsWednesday()
```
    

- [[cDate::IsWeekday()]]
```
     public  boolean libdatephp\cDate::IsWeekday()
```
    

- [[cDate::IsWeekend()]]
```
     public  boolean libdatephp\cDate::IsWeekend()
```
    

- [[cDate::IsYesterday()]]
```
     public  boolean libdatephp\cDate::IsYesterday()
```
    

- [[cDate::LOM()]]
```
     public  integer libdatephp\cDate::LOM()
```
    

- [[cDate::LOQ()]]
```
     public  integer libdatephp\cDate::LOQ()
```
    

- [[cDate::LOW()]]
```
     public  integer libdatephp\cDate::LOW()
```
    

- [[cDate::LOY()]]
```
     public  integer libdatephp\cDate::LOY()
```
    

- [[cDate::Max()]]
```
     public  \libdatephp\cDate libdatephp\cDate::Max(mixed $cmp)
```
    

- [[cDate::MaxWeekday()]]
```
     public  integer libdatephp\cDate::MaxWeekday()
```
    

- [[cDate::Min()]]
```
     public  \libdatephp\cDate libdatephp\cDate::Min(mixed $cmp)
```
    

- [[cDate::Month()]]
```
     public  integer libdatephp\cDate::Month()
```
    

- [[cDate::Month0()]]
```
     public  string libdatephp\cDate::Month0()
```
    

- [[cDate::NOQ()]]
```
     public  integer libdatephp\cDate::NOQ()
```
    

- [[cDate::NOW()]]
```
     public  integer libdatephp\cDate::NOW()
```
    

- [[cDate::PrintOn()]]
```
     public  mixed libdatephp\cDate::PrintOn(resource $fptr)
```
    

- [[cDate::Quarter()]]
```
     public  integer libdatephp\cDate::Quarter()
```
    

- [[cDate::ScanFrom()]]
```
     public  mixed libdatephp\cDate::ScanFrom(resource $fptr)
```
    

- [[cDate::SeekWeekday()]]
```
     public  mixed libdatephp\cDate::SeekWeekday(integer $weekday, integer $direction, boolean $skipper)
```
    

- [[cDate::SetDate()]]
```
     public  mixed libdatephp\cDate::SetDate(mixed $m, integer $d, integer $y)
```
    

- [[cDate::SetDay()]]
```
     public  mixed libdatephp\cDate::SetDay(integer $d)
```
    

- [[cDate::SetMonth()]]
```
     public  mixed libdatephp\cDate::SetMonth(integer $m)
```
    

- [[cDate::SetTimeStamp()]]
```
     public  mixed libdatephp\cDate::SetTimeStamp(integer $j)
```
    

- [[cDate::SetToday()]]
```
     public  mixed libdatephp\cDate::SetToday()
```
    

- [[cDate::SetWOQ()]]
```
     public  mixed libdatephp\cDate::SetWOQ(integer $w, integer $wd)
```
    

- [[cDate::SetWOY()]]
```
     public  mixed libdatephp\cDate::SetWOY(integer $w, integer $wd)
```
    

- [[cDate::SetYear()]]
```
     public  mixed libdatephp\cDate::SetYear(integer $y)
```
    

- [[cDate::Skip()]]
```
     public  mixed libdatephp\cDate::Skip(integer $count)
```
    

- [[cDate::TimeStamp()]]
```
     public  integer libdatephp\cDate::TimeStamp()
```
    

- [[cDate::WOM()]]
```
     public  integer libdatephp\cDate::WOM()
```
    

- [[cDate::WOQ()]]
```
     public  integer libdatephp\cDate::WOQ()
```
    

- [[cDate::WOY()]]
```
     public  integer libdatephp\cDate::WOY()
```
    

- [[cDate::Weekday()]]
```
     public  integer libdatephp\cDate::Weekday()
```
    

- [[cDate::Year()]]
```
     public  integer libdatephp\cDate::Year()
```
    

- [[cDate::__construct()]]
```
     public  \libdatephp\cDate libdatephp\cDate::__construct(mixed $m, mixed $d, integer $y)
```
    

- [[cDate::eq()]]
```
     public  boolean libdatephp\cDate::eq(mixed $cmp)
```
    

- [[cDate::ge()]]
```
     public  boolean libdatephp\cDate::ge(mixed $cmp)
```
    

- [[cDate::gt()]]
```
     public  boolean libdatephp\cDate::gt(mixed $cmp)
```
    

- [[cDate::le()]]
```
     public  boolean libdatephp\cDate::le(mixed $cmp)
```
    

- [[cDate::lt()]]
```
     public  boolean libdatephp\cDate::lt(mixed $cmp)
```
    
