Method WeeksOfYear( )
-----
```
 public   integer libdatephp\cDateISO::WeeksOfYear(integer $year)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

WeeksOfYear() returns the number of weeks in the year $year

Kalenderwochen nach ISO-8601 (so wie wir in Deutschland Wochen zählen)
Ein Jahr kann in Deutschland 52 oder 53 Wochen enthalten.
Die erste Woche im Jahr ist die Woche, die mindestens 4 Tage enthält. Und jede Woche fängt mit einem Montag
an und endet am Sonntag. So kann es sein, dass der 31. Dezember in der Woche 1 des Folgejahres liegt oder
der 1. Januar in der letzten Kalenderwoche des Vorjahres.
Kalenderwochen in den USA
Ein Jahr hat in den USA 53 Wochen - Schaltjahre können 54 Wochen haben. Die erste Woche im Jahr beginnt in
den USA immer mit dem 1 Januar; Samstag ist der letzte Tag der Woche. Kalenderwochen können in den USA somit
weniger als 7 Tage enthalten. Dafür ragen Kalenderwochen nicht in andere Jahre hinein.

Example:

```
     $dt = new \libdatephp\cDate( 1, 1, 2014 );
     for ( $i = 2013; $i &lt; 2021; $i++ ) {
	$dt-&gt;SetYear( $i );
	$woy = $dt-&gt;WeeksOfYear( );
	$dt = $dt-&gt;FirstWeekOfYearISO( );
	echo &quot;\n The first week of the ISO year &quot; . $i . &#039; starts on the &#039; . $dt-&gt;AsSQL( );
	echo &#039;. The year has &#039; . $woy . &#039; calendar weeks &#039;;
}
```



#### Arguments
* $year **integer** - &lt;p&gt;the year&lt;/p&gt;


#### Returns
    integer the week count of the actual year


See also
----------


- [[cDateISO::NOW()]]
- [[cDateISO::WOM()]]
- [[cDateISO::WOY()]]
- [[cDateISO::WeeksInQuarter()]]
- [[cDateISO::WeeksOfMonth()]]
- [[cDateISO::WeeksOfYear()]]
