Constant STRATEGY_DIRECTION_BACKWARD( )
===============
    const STRATEGY_DIRECTION_BACKWARD = 2

* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp::cDateStrategySimpleInterval.md)

The STRATEGY_DIRECTION_XXX constants control the behaviour of the algorithm, when certain situations take place.

These circumstances are:

	the algorithm encounters a saturday (defined by $m_directionOnSaturday)
	the algorithm encounters a sunday (defined by $m_directionOnSunday)
	the algorithm encounters a celebrity (defined by $m_directionOnCelebrity)
	the algorithm encounters a holiday (defined by $m_directionOnHoliday)
	the algorithm encounters an impossible situation (defined by $m_directionOnImpossible)

STRATEGY_DIRECTION_LEAVE defines, that the calculated date should stay on it&#039;s place in the time line
STRATEGY_DIRECTION_BACKWARD defines, that the calculated date should be placed on the next possible place in the past:Search a fitting place before the calculated date
STRATEGY_DIRECTION_FORWARD defines, that the calculated date should be placed on the next possible place in the future:Search a fitting place after the calculated date
STRATEGY_DIRECTION_ABOLISH defines, that the calculated date should be abolished.





