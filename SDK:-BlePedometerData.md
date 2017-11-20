This class is contained in sdk, which is used to return the pedometer data read from VitalSigns-Watch.
This class contains several methods.

## _int getYear()_
It returns the year of the pedometer data, for example, 2017.

## _int getMonth()_
It returns the month of the pedometer data, for example, 11 is November.

## _int getDay()_
It returns the day of the pedometer data, for example, 1 is the 1st day of the month.

## _int getInterval()_
It returns the interval of the pedometer data records. 30 means the pedometer data contain the steps in 30 minutes.
In current SDK version, the time interval is 30.

## _int getTimeIndex()_
It returns the time index of the pedometer data.
In current SDK version, the index is started from 0 to 47, and the time interval is 30, which can be read by _getInterval()_. For example, index 0 means the pedometer data was recorded started from 00:00 to 00:30; index 1 means 00:30 to 01:00; index 47 means 23:30 to 24:00.

## _int getTotalStep()_

## _int getRunStep()_

# static methods

Following static methods are used to convert steps to distance or calories.

## _float getDistance(int height, int steps)_

## _float getCalories(float distance, int weight)_

## _float getCalories(int height, int steps, int weight)_
