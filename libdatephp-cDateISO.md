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



-   [[cDateISO::$m_day]]


-   [[cDateISO::$m_dow]]


-   static  [[cDateISO::$m_iso_weeks]]


-   static  [[cDateISO::$m_iso_weeks_leap]]


-   [[cDateISO::$m_month]]


-   [[cDateISO::$m_timestamp]]


-   [[cDateISO::$m_year]]



## methods of class cDateISO
-------


* [[cDateISO::CalculateWeekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     protected  mixed libdatephp\cDate::CalculateWeekday()
```



* [[cDateISO::FirstWeekOfMonthISO2()]]



* [[cDateISO::IsLeapThursday()]]



* [[cDateISO::_leapyear()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     protected  boolean libdatephp\cDate::_leapyear(integer $year)
```



* [[cDateISO::_weekday()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     protected  integer libdatephp\cDate::_weekday($month, $day, $year)
```



* [[cDateISO::mdy2ts()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     protected  mixed libdatephp\cDate::mdy2ts()
```



* [[cDateISO::ts2mdy()]]

  * This method is defined by [libdatephp\cDate](libdatephp-cDate)

```
     protected  mixed libdatephp\cDate::ts2mdy()
```


