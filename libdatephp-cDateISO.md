libdatephp\\cDateISO
-------


* Class name: cDateISO
* Namespace: libdatephp
* Parent class: [libdatephp\cDate](libdatephp-cDate)



Objects of the class cDateISO represent single dates represnted by ISO 8601 week numbers.

The ISO week date system is effectively a leap week calendar system that is part of the ISO 8601 date and time
standard issued by the International Organization for Standardization (ISO) since 1988 (last revised in 2004)
and, before that, it was defined in ISO (R) 2015 since 1971. It is used (mainly) in government and business for
fiscal years, as well as in timekeeping. This was previously known as "Industrial date coding". The system
specifies a week year atop the Gregorian calendar by defining a notation for ordinal weeks of the year.

ISO 8601

Der Kalender ordnet Zeiträume, indem er Tage zu Wochen, Wochen zu Monaten und Monaten zu Jahren zusammenfasst.
Für die Darstellung von Datum und Uhrzeit ist die internationale Norm ISO 8601 zuständig. Diese Regeln hält die
deutschsprachige Kalender Industrie ohne Ausnahme ein. So beginnt seit 1976 jede Woche mit Montag und endet mit
dem Sonntag. In anderen Ländern, wie zum Beispiel den USA, Mexiko, Australien und Kanada, fangen die Wochen mit
dem Sonntag als ersten Wochentag an und endet mit dem Samstag. Weitere wichtige Regeln der ISO 8601 in Bezug
auf die Kalenderwoche:

 Eine neue Kalenderwoche (kurz KW) beginnt immer am Montag.
 Unvollständige Kalenderwochen gibt es nicht, jede Woche hat exakt sieben Tage.
 Mit den ersten vier Tagen des neuen Jahres, beginnt die erste Kalenderwoche.
 Der vierte Januar liegt immer in der ersten Kalenderwoche.


## constants of class cDateISO
----------



- [[cDateISO::DOW_FRIDAY]] 

- [[cDateISO::DOW_MONDAY]] 

- [[cDateISO::DOW_SATURDAY]] 

- [[cDateISO::DOW_SUNDAY]] 

- [[cDateISO::DOW_THURSDAY]] 

- [[cDateISO::DOW_TUESDAY]] 

- [[cDateISO::DOW_WEDNESDAY]] 

- [[cDateISO::ISO_FRIDAY]] 

- [[cDateISO::ISO_MONDAY]] 

- [[cDateISO::ISO_SATURDAY]] 

- [[cDateISO::ISO_SUNDAY]] 

- [[cDateISO::ISO_THURSDAY]] 

- [[cDateISO::ISO_TUESDAY]] 

- [[cDateISO::ISO_WEDNESDAY]] 

- [[cDateISO::SEEK_BACKWARDS]] 

- [[cDateISO::SEEK_FORWARD]] 


## properties of class cDateISO
----------



-   static  [[cDateISO::$m_a_iso_numbers_leap]]


-   static  [[cDateISO::$m_a_iso_numbers_norm]]


-   static  [[cDateISO::$m_month_days]]


-   static  [[cDateISO::$m_month_days_leap]]


-   [[cDateISO::$version]]



## methods of class cDateISO
-------


* [[cDateISO::AddDays()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::AddDays(integer $diff)
```



* [[cDateISO::AddMonths()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::AddMonths(integer $diff)
```



* [[cDateISO::AddWeeks()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::AddWeeks(integer $diff)
```



* [[cDateISO::AddYears()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::AddYears(integer $diff)
```



* [[cDateISO::AsAMPM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsAMPM()
```



* [[cDateISO::AsDMY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsDMY()
```



* [[cDateISO::AsDMY0()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsDMY0()
```



* [[cDateISO::AsDate()]]



* [[cDateISO::AsISO8601()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsISO8601()
```



* [[cDateISO::AsMDY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsMDY()
```



* [[cDateISO::AsMDY0()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsMDY0()
```



* [[cDateISO::AsRFC2822()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsRFC2822()
```



* [[cDateISO::AsSQL()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsSQL()
```



* [[cDateISO::AsSwatch()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsSwatch()
```



* [[cDateISO::AsTimeStamp()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::AsTimeStamp()
```



* [[cDateISO::AsUTC()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::AsUTC()
```



* [[cDateISO::As_ampm()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::As_ampm()
```



* [[cDateISO::BOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::BOM()
```



* [[cDateISO::BOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::BOQ()
```



* [[cDateISO::BOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::BOW()
```



* [[cDateISO::BOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::BOY()
```



* [[cDateISO::BelongsToMonth()]]



* [[cDateISO::C_Month_Long_DE()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Month_Long_DE()
```



* [[cDateISO::C_Month_Long_EN()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Month_Long_EN()
```



* [[cDateISO::C_Month_Short_DE()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Month_Short_DE()
```



* [[cDateISO::C_Month_Short_EN()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Month_Short_EN()
```



* [[cDateISO::C_Weekday_Long_DE()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Weekday_Long_DE()
```



* [[cDateISO::C_Weekday_Long_EN()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Weekday_Long_EN()
```



* [[cDateISO::C_Weekday_Short_DE()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Weekday_Short_DE()
```



* [[cDateISO::C_Weekday_Short_EN()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::C_Weekday_Short_EN()
```



* [[cDateISO::CheckDate()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::CheckDate(integer $month, integer $day, integer $year)
```



* [[cDateISO::DOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::DOM()
```



* [[cDateISO::DOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::DOQ()
```



* [[cDateISO::DOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::DOW()
```



* [[cDateISO::DOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::DOY()
```



* [[cDateISO::Day()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::Day()
```



* [[cDateISO::Day0()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::Day0()
```



* [[cDateISO::Dec()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::Dec()
```



* [[cDateISO::EOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::EOM()
```



* [[cDateISO::EOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::EOQ()
```



* [[cDateISO::EOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::EOW()
```



* [[cDateISO::EOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::EOY()
```



* [[cDateISO::FirstMondayOfJanuary()]]



* [[cDateISO::FirstWeekOfMonth()]]



* [[cDateISO::FromAnyString()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromAnyString(string $str)
```



* [[cDateISO::FromDMY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromDMY($str)
```



* [[cDateISO::FromDate()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromDate($obj)
```



* [[cDateISO::FromMDY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromMDY($str)
```



* [[cDateISO::FromMonthYear()]]



* [[cDateISO::FromSQL()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromSQL($str)
```



* [[cDateISO::FromTimestamp()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::FromTimestamp($ts)
```



* [[cDateISO::GoBOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoBOM()
```



* [[cDateISO::GoBOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoBOQ()
```



* [[cDateISO::GoBOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoBOW()
```



* [[cDateISO::GoBOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoBOY()
```



* [[cDateISO::GoEOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoEOM()
```



* [[cDateISO::GoEOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoEOQ()
```



* [[cDateISO::GoEOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoEOW()
```



* [[cDateISO::GoEOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::GoEOY()
```



* [[cDateISO::GoWOM()]]



* [[cDateISO::GoWOY()]]



* [[cDateISO::InApril()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InApril()
```



* [[cDateISO::InAugust()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InAugust()
```



* [[cDateISO::InDecember()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InDecember()
```



* [[cDateISO::InFebruary()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InFebruary()
```



* [[cDateISO::InJanuary()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InJanuary()
```



* [[cDateISO::InJuly()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InJuly()
```



* [[cDateISO::InJune()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InJune()
```



* [[cDateISO::InMarch()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InMarch()
```



* [[cDateISO::InMay()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InMay()
```



* [[cDateISO::InNovember()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InNovember()
```



* [[cDateISO::InOctober()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InOctober()
```



* [[cDateISO::InSeptember()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::InSeptember()
```



* [[cDateISO::Inc()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::Inc()
```



* [[cDateISO::IsCurrentMonth()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsCurrentMonth()
```



* [[cDateISO::IsCurrentYear()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsCurrentYear()
```



* [[cDateISO::IsDST()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsDST()
```



* [[cDateISO::IsFriday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsFriday()
```



* [[cDateISO::IsFuture()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsFuture()
```



* [[cDateISO::IsLeapYear()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsLeapYear()
```



* [[cDateISO::IsLongYear()]]



* [[cDateISO::IsMonday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsMonday()
```



* [[cDateISO::IsPast()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsPast()
```



* [[cDateISO::IsSaturday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsSaturday()
```



* [[cDateISO::IsSommerzeit()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsSommerzeit()
```



* [[cDateISO::IsSunday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsSunday()
```



* [[cDateISO::IsThursday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsThursday()
```



* [[cDateISO::IsToday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsToday()
```



* [[cDateISO::IsTomorrow()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsTomorrow()
```



* [[cDateISO::IsTuesday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsTuesday()
```



* [[cDateISO::IsWednesday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsWednesday()
```



* [[cDateISO::IsWeekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsWeekday()
```



* [[cDateISO::IsWeekend()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsWeekend()
```



* [[cDateISO::IsYesterday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::IsYesterday()
```



* [[cDateISO::LOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::LOM()
```



* [[cDateISO::LOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::LOQ()
```



* [[cDateISO::LOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::LOW()
```



* [[cDateISO::LOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::LOY()
```



* [[cDateISO::LastSundayOfMonth()]]



* [[cDateISO::LastSundayOfYear()]]



* [[cDateISO::LastWeekOfMonth()]]



* [[cDateISO::Max()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::Max(mixed $cmp)
```



* [[cDateISO::MaxWeekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::MaxWeekday()
```



* [[cDateISO::Min()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::Min(mixed $cmp)
```



* [[cDateISO::Month()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::Month()
```



* [[cDateISO::Month0()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  string libdatephp\cDate::Month0()
```



* [[cDateISO::NOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::NOQ()
```



* [[cDateISO::NOW()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::NOW()
```



* [[cDateISO::PrintOn()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::PrintOn(resource $fptr)
```



* [[cDateISO::Quarter()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::Quarter()
```



* [[cDateISO::ScanFrom()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::ScanFrom(resource $fptr)
```



* [[cDateISO::SeekWeekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SeekWeekday(integer $weekday, integer $direction, boolean $skipper)
```



* [[cDateISO::SetDate()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetDate(mixed $m, integer $d, integer $y)
```



* [[cDateISO::SetDay()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetDay(integer $d)
```



* [[cDateISO::SetMonth()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetMonth(integer $m)
```



* [[cDateISO::SetTimeStamp()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetTimeStamp(integer $j)
```



* [[cDateISO::SetToday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetToday()
```



* [[cDateISO::SetWOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetWOQ(integer $w, integer $wd)
```



* [[cDateISO::SetWOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetWOY(integer $w, integer $wd)
```



* [[cDateISO::SetYear()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::SetYear(integer $y)
```



* [[cDateISO::Skip()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  mixed libdatephp\cDate::Skip(integer $count)
```



* [[cDateISO::TimeStamp()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::TimeStamp()
```



* [[cDateISO::WOM()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::WOM()
```



* [[cDateISO::WOQ()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::WOQ()
```



* [[cDateISO::WOY()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::WOY()
```



* [[cDateISO::Weekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::Weekday()
```



* [[cDateISO::WeeksInQuarter()]]



* [[cDateISO::WeeksInYear()]]



* [[cDateISO::WeeksOfMonth()]]



* [[cDateISO::WeeksOfYear()]]



* [[cDateISO::Year()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  integer libdatephp\cDate::Year()
```



* [[cDateISO::__construct()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  \libdatephp\cDate libdatephp\cDate::__construct(mixed $m, mixed $d, integer $y)
```



* [[cDateISO::eq()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::eq(mixed $cmp)
```



* [[cDateISO::ge()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::ge(mixed $cmp)
```



* [[cDateISO::gt()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::gt(mixed $cmp)
```



* [[cDateISO::le()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::le(mixed $cmp)
```



* [[cDateISO::lt()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     public  boolean libdatephp\cDate::lt(mixed $cmp)
```


