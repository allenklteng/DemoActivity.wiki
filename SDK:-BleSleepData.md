This class is contained in sdk, which is used to return the sleep monitor data read from VitalSigns-Watch.
This class contains several methods.

The sleep monitor data records the time when sleep mode changed, for example wake-up, from 1 to 0, entering sleep, from 0 to 1, or entering deep sleep, from 1 to 2.

## _int getYear()_
It returns the year of the sleep monitor data, for example, 2017.

## _int getMonth()_
It returns the month of the sleep monitor data, for example, 11 is November.

## _int getDay()_
It returns the day of the sleep monitor data, for example, 1 is the 1st day of the month.

## _int getHour()_
It returns the hour of the sleep monitor data, from 0 to 23.

## _int getMinute()_
It returns the minute of the sleep monitor data, from 0 to 59.

## _int getMode()_
It returns the mode of the sleep monitor data, where 0 is wake-up, 1 is sleep, and 2 is deep sleep mode.
