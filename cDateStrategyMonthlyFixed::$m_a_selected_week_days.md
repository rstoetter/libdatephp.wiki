Property $m_a_selected_week_days
===============
 protected   protected array $m_a_selected_week_days = array()

* Namespace : libdatephp
* Class name: [cDateStrategyMonthlyFixed](libdatephp-cDateStrategyMonthlyFixed)

The ordered arrays $m_a_selected_weeks and $m_a_selected_week_days contain the selected weeks and days of week, on which events are
possible.

The week numbers are one-based. The value 1 means the first week of a month and 5 the fith week. the value of self::CONST_ANY_WEEK means the  &#039;last week&#039;
The week day numbers are zero-based integers ( first day of week = 0 ) which stand for the days of week to reserve for events

$m_a_selected_weeks the one-based week numbers
$m_a_selected_week_days the zero-based week day numbers





