Method MoveDateIfNecessary( )
-----
```
 public   \libdatephp\cDate libdatephp\cDateStrategy::MoveDateIfNecessary($date)
```
* Namespace : libdatephp
* Class name: [cDateStrategySimpleInterval](libdatephp-cDateStrategySimpleInterval)
* This method is defined by [libdatephp\cDateStrategy](libdatephp-cDateStrategy)

The method MoveDateIfNecessary( ) moves the cDate $date, when a special situation happens.

The STRATEGY_DIRECTION_XXX constants control the behaviour of the algorithm, when certain situations take place.

These circumstances are:

	the algorithm encounters a saturday (defined by $m_directionOnSaturday)
	the algorithm encounters a sunday (defined by $m_directionOnSunday)
	the algorithm encounters a celebrity (defined by $m_directionOnCelebrity)
	the algorithm encounters an impossible situation (defined by $m_directionOnImpossible)

STRATEGY_DIRECTION_LEAVE defines, that the calculated date should stay on it&#039;s place in the time line
STRATEGY_DIRECTION_BACKWARD defines, that the calculated date should be placed on the next possible place in the past:Search a fitting place before the calculated date
STRATEGY_DIRECTION_FORWARD defines, that the calculated date should be placed on the next possible place in the future:Search a fitting place after the calculated date
STRATEGY_DIRECTION_ABOLISH defines, that the calculated date should be abolished.



#### Arguments
* $date **mixed** - &lt;p&gt;cDate The date, which possibly has to be moved&lt;/p&gt;


#### Returns
    \libdatephp\cDate the new cDate, which has been moved or null, if the new date could not be moved


See also
----------


- [[cDateStrategy::IsUnderflow()]]
- [[cDateStrategy::IsOverflow()]]
- [[cDateStrategy::SetEndDate()]]
- [[cDateStrategy::GetEndDate()]]
