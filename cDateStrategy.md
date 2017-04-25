\libdatephp\cDateStrategy

cDateStrategy is an ABSTRACT base class and a framework for derived classes which calculate recurring events.

There are several child classes for specialized tasks:

- [[cDateStrategyDaily]]
- [[cDateStrategyDailyFixed]]
- [[cDateStrategyMonthly]]
- [[cDateStrategyMonthlyFixed]]
- [[cDateStrategyNoInterval]]
- [[cDateStrategySimpleDate]]
- [[cDateStrategySimpleInterval]]
- [[cDateStrategyWeekly]]

abstract methods are:

- IsValid( )
- GetFollower( )
- GetFirstDate( )
- FromString( )

all objects have one calendar with celebrities in common and each object has its own calendar with holidays

