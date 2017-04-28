Method __construct( )
-----
```
 public   \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct($start_date, $end_date, $language, $directionOnSaturday, $directionOnSunday, $directionOnCelebrity, $directionOnHoliday, $directionOnImpossible)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The constructor of cDateStrategy

Example:



#### Arguments
* $start_date **mixed** - &lt;p&gt;cDate the date, from which the calcultions should start. If it is null, then the actual date will be used. $start_date defaults to null&lt;/p&gt;
* $end_date **mixed** - &lt;p&gt;cDate the date, where the calcultions should stop. If it is null, then there is no ending date for the calculations. $end_date defaults to null&lt;/p&gt;
* $language **mixed** - &lt;p&gt;string the language for messages. (&#039;de_de&#039;, &#039;en_en&#039; or &#039;fr_fr&#039;). It defaults to &#039;en_en&#039;.&lt;/p&gt;
* $directionOnSaturday **mixed** - &lt;p&gt;int controls how to proceed, when the algorithm encounters a saturday. It defaults to self::STRATEGY_DIRECTION_LEAVE.&lt;/p&gt;
* $directionOnSunday **mixed** - &lt;p&gt;int controls how to proceed, when the algorithm encounters a sunday. It defaults to self::STRATEGY_DIRECTION_LEAVE.&lt;/p&gt;
* $directionOnCelebrity **mixed** - &lt;p&gt;int controls how to proceed, when the algorithm encounters a celebrity. It defaults to self::STRATEGY_DIRECTION_LEAVE.&lt;/p&gt;
* $directionOnHoliday **mixed**
* $directionOnImpossible **mixed** - &lt;p&gt;int controls how to proceed, when the algorithm encounters an impossible situation. It defaults to self::STRATEGY_DIRECTION_FORWARD.&lt;/p&gt;


#### Returns
    \libdatephp\cDateStrategy 




