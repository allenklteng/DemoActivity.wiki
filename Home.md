# Welcome to the DemoActivity wiki!

## [PedometerFragment](https://github.com/allenklteng/DemoActivity/wiki/PedometerFragment)
It is used to show the pedometer data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, _OnPedometerFragmentListener_.

## [SleepMonitorFragment](https://github.com/allenklteng/DemoActivity/wiki/SleepMonitorFragment)
It is used to show the sleep monitor data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, OnSleepMonitorFragmentListener.

## [SDK: BlePedometerData](https://github.com/allenklteng/DemoActivity/wiki/SDK:-BlePedometerData)
This class is contained in sdk, which is used to return the pedometer data read from VitalSigns-Watch. This class contains several methods to read/convert pedometer data.

## [SDK: BleSleepData](https://github.com/allenklteng/DemoActivity/wiki/SDK:-BleSleepData)
This class is contained in sdk, which is used to return the sleep monitor data read from VitalSigns-Watch. This class contains several methods.

The sleep monitor data records the time when sleep mode changed, for example wake-up, from 1 to 0, entering sleep, from 0 to 1, or entering deep sleep, from 1 to 2.