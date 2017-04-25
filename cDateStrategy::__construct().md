<<<<<<< HEAD
Method __construct( )
===============
 public   \libdatephp\cDateStrategy libdatephp\cDateStrategy::__construct()

* Namespace : libdatephp
* Class name: cDateStrategy

The constructor of cDateStrategy

Example:





=======
__construct(  $start_date = null,   $end_date = null,   $language = 'en_en',   $directionOnSaturday = self::STRATEGY_DIRECTION_LEAVE,   $directionOnSunday = self::STRATEGY_DIRECTION_LEAVE,   $directionOnCelebrity = self::STRATEGY_DIRECTION_LEAVE, $m_directionOnHoliday = self::STRATEGY_DIRECTION_LEAVE,,  $directionOnImpossible = self::STRATEGY_DIRECTION_FORWARD) : \libdatephp\cDateStrategy

The constructor of [[cDateStrategy]]

## Example:

## Parameters

$start_date	
cDate the date, from which the calcultions should start. If it is null, then the actual date will be used. $start_date defaults to null

$end_date	
cDate the date, where the calcultions should stop. If it is null, then there is no ending date for the calculations. $end_date defaults to null

$language	
string the language for messages. ('de_de', 'en_en' or 'fr_fr'). It defaults to 'en_en'.

$directionOnSaturday	
int controls how to proceed, when the algorithm encounters a saturday. It defaults to self::STRATEGY_DIRECTION_LEAVE.

$directionOnSunday	
int controls how to proceed, when the algorithm encounters a sunday. It defaults to self::STRATEGY_DIRECTION_LEAVE.

$directionOnCelebrity	
int controls how to proceed, when the algorithm encounters a celebrity. It defaults to self::STRATEGY_DIRECTION_LEAVE.

$directionOnHoliday
int controls how to proceed, when the algorithm encounters a holiday. It defaults to self::STRATEGY_DIRECTION_LEAVE.


$directionOnImpossible	
int controls how to proceed, when the algorithm encounters an impossible situation. It defaults to self::STRATEGY_DIRECTION_FORWARD.

## Returns

\libdatephp\cDateStrategy
>>>>>>> 5cfa67080da6e3e78b002cd28358d7b6c89dddb8
