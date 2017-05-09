Method GoWOY( )
-----
```
 public   mixed libdatephp\cDateISO::GoWOY(integer $woy, integer $year, integer $dow)
```
* Namespace : libdatephp
* Class name: [cDateISO](libdatephp-cDateISO)
* This method is defined by [libdatephp\cDateISO](libdatephp-cDateISO)

GoWOY( ) sets the internal date to the date, which is defined by the ISO week $woy, the year $year and
the ISO weekday $dow.

Example:

```
```



#### Arguments
* $woy **integer** - &lt;p&gt;the ISO week number for the week in the year&lt;/p&gt;
* $year **integer** - &lt;p&gt;the year to use. If it is null, then the year part of the internal date will be used. Defaults to null.&lt;/p&gt;
* $dow **integer** - &lt;p&gt;the ISO day of week number for the weekday to position the date on. If it is null, then the ISO_MONDAY will be used. Defaults to null.&lt;/p&gt;



See also
----------


- [[cDateISO::WOY()]]
