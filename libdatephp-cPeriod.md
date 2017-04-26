libdatephp\\cPeriod
-------


* Class name: cPeriod
* Namespace: libdatephp



The class cPeriod represents a period of time with a starting and an ending date




## constants of class cPeriod
----------



- [[cPeriod::Representation_DMY]] 

- [[cPeriod::Representation_MDY]] 

- [[cPeriod::Representation_SQL]] 






## methods of class cPeriod
-------


- [[cPeriod::AddMonths()]]
```
     public  mixed libdatephp\cPeriod::AddMonths(integer $i)
```
    

- [[cPeriod::AddWeeks()]]
```
     public  mixed libdatephp\cPeriod::AddWeeks(integer $i)
```
    

- [[cPeriod::AddYears()]]
```
     public  mixed libdatephp\cPeriod::AddYears(integer $i)
```
    

- [[cPeriod::Adjust()]]
```
     public  mixed libdatephp\cPeriod::Adjust(mixed $p)
```
    

- [[cPeriod::AsString()]]
```
     public  string libdatephp\cPeriod::AsString(integer $representation)
```
    

- [[cPeriod::Contains()]]
```
     public  boolean libdatephp\cPeriod::Contains(mixed $obj)
```
    

- [[cPeriod::Dec()]]
```
     public  mixed libdatephp\cPeriod::Dec()
```
    

- [[cPeriod::EndsAfter()]]
```
     public  boolean libdatephp\cPeriod::EndsAfter(mixed $obj)
```
    

- [[cPeriod::EndsBefore()]]
```
     public  boolean libdatephp\cPeriod::EndsBefore(mixed $obj)
```
    

- [[cPeriod::ForEachDate()]]
```
     public  mixed libdatephp\cPeriod::ForEachDate(string $func)
```
    

- [[cPeriod::ForEachWeekday()]]
```
     public  mixed libdatephp\cPeriod::ForEachWeekday(string $func)
```
    

- [[cPeriod::GetDiff()]]
```
     public  integer libdatephp\cPeriod::GetDiff()
```
    

- [[cPeriod::GetFirst()]]
```
     public  \libdatephp\cDate libdatephp\cPeriod::GetFirst()
```
    

- [[cPeriod::GetLast()]]
```
     public  \libdatephp\cDate libdatephp\cPeriod::GetLast()
```
    

- [[cPeriod::GetLen()]]
```
     public  integer libdatephp\cPeriod::GetLen()
```
    

- [[cPeriod::GetN()]]
```
     public  \libdatephp\cDate libdatephp\cPeriod::GetN(integer $n)
```
    

- [[cPeriod::GetWeekdayCount()]]
```
     public  integer libdatephp\cPeriod::GetWeekdayCount()
```
    

- [[cPeriod::GoBOM()]]
```
     public  mixed libdatephp\cPeriod::GoBOM()
```
    

- [[cPeriod::GoBOQ()]]
```
     public  mixed libdatephp\cPeriod::GoBOQ()
```
    

- [[cPeriod::GoBOW()]]
```
     public  mixed libdatephp\cPeriod::GoBOW()
```
    

- [[cPeriod::GoBOY()]]
```
     public  mixed libdatephp\cPeriod::GoBOY()
```
    

- [[cPeriod::GoEOM()]]
```
     public  mixed libdatephp\cPeriod::GoEOM()
```
    

- [[cPeriod::GoEOQ()]]
```
     public  mixed libdatephp\cPeriod::GoEOQ()
```
    

- [[cPeriod::GoEOW()]]
```
     public  mixed libdatephp\cPeriod::GoEOW()
```
    

- [[cPeriod::GoEOY()]]
```
     public  mixed libdatephp\cPeriod::GoEOY()
```
    

- [[cPeriod::Inc()]]
```
     public  mixed libdatephp\cPeriod::Inc()
```
    

- [[cPeriod::IsValid()]]
```
     public  Boolean libdatephp\cPeriod::IsValid()
```
    

- [[cPeriod::JustOneDay()]]
```
     public  boolean libdatephp\cPeriod::JustOneDay()
```
    

- [[cPeriod::NthDay()]]
```
     public  integer libdatephp\cPeriod::NthDay()
```
    

- [[cPeriod::NthMonth()]]
```
     public  integer libdatephp\cPeriod::NthMonth()
```
    

- [[cPeriod::NthQuarter()]]
```
     public  integer libdatephp\cPeriod::NthQuarter()
```
    

- [[cPeriod::NthWeek()]]
```
     public  integer libdatephp\cPeriod::NthWeek()
```
    

- [[cPeriod::NthYear()]]
```
     public  integer libdatephp\cPeriod::NthYear()
```
    

- [[cPeriod::Overlaps()]]
```
     public  boolean libdatephp\cPeriod::Overlaps(mixed $obj)
```
    

- [[cPeriod::PassedMonths()]]
```
     public  integer libdatephp\cPeriod::PassedMonths()
```
    

- [[cPeriod::PassedQuarters()]]
```
     public  integer libdatephp\cPeriod::PassedQuarters()
```
    

- [[cPeriod::PassedWeeks()]]
```
     public  integer libdatephp\cPeriod::PassedWeeks()
```
    

- [[cPeriod::PassedYears()]]
```
     public  integer libdatephp\cPeriod::PassedYears()
```
    

- [[cPeriod::PrintOn()]]
```
     public  mixed libdatephp\cPeriod::PrintOn(resource $fptr)
```
    

- [[cPeriod::SameEnd()]]
```
     public  boolean libdatephp\cPeriod::SameEnd(mixed $obj)
```
    

- [[cPeriod::SameStart()]]
```
     public  boolean libdatephp\cPeriod::SameStart(mixed $obj)
```
    

- [[cPeriod::ScanFrom()]]
```
     public  mixed libdatephp\cPeriod::ScanFrom(resource $fptr)
```
    

- [[cPeriod::Set()]]
```
     public  mixed libdatephp\cPeriod::Set(\libdatephp\cDate $oFirst, \libdatephp\cDate $oLast)
```
    

- [[cPeriod::SetFirst()]]
```
     public  mixed libdatephp\cPeriod::SetFirst(\libdatephp\cDate $oFirst)
```
    

- [[cPeriod::SetLast()]]
```
     public  mixed libdatephp\cPeriod::SetLast($oLast)
```
    

- [[cPeriod::SetLen()]]
```
     public  mixed libdatephp\cPeriod::SetLen(integer $len)
```
    

- [[cPeriod::SetToday()]]
```
     public  mixed libdatephp\cPeriod::SetToday()
```
    

- [[cPeriod::Skip()]]
```
     public  mixed libdatephp\cPeriod::Skip(integer $i)
```
    

- [[cPeriod::StartsAfter()]]
```
     public  boolean libdatephp\cPeriod::StartsAfter(mixed $obj)
```
    

- [[cPeriod::StartsBefore()]]
```
     public  boolean libdatephp\cPeriod::StartsBefore(mixed $obj)
```
    

- [[cPeriod::__construct()]]
```
     public  \libdatephp\cPeriod libdatephp\cPeriod::__construct(mixed $a, mixed $b, integer $c, integer $d, integer $e, integer $f)
```
    
