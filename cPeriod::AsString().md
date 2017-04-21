AsString(  $representation = self::Representation_DMY) : string

AsString() returns a string of the period of time in day.month.year notation.

## Example:

use libdatephp;

$p = new cPeriod( new cDate( 11, 23, 2016 ), new cDate( 11, 25, 2016 ) );

echo $p->AsString( );

## Parameters

$representation	
how the output string should be formatted - defaults to self::Representation_DMY ( DMY notation). Can be set to Representation_MDY or Representation_SQL, too

## Returns
a string with the dates of the period of time