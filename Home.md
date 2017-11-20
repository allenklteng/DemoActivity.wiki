# Welcome to the DemoActivity wiki!

## [PedometerFragment](https://github.com/allenklteng/DemoActivity/wiki/PedometerFragment)
It is used to show the pedometer data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, _OnPedometerFragmentListener_.

## [SleepMonitorFragment](https://github.com/allenklteng/DemoActivity/wiki/SleepMonitorFragment)
It is used to show the sleep monitor data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, OnSleepMonitorFragmentListener.

## [SDK: BlePedometerData](https://github.com/allenklteng/DemoActivity/wiki/SDK:-BlePedometerData)
This class is contained in sdk, which is used to return the pedometer data read from VitalSigns-Watch. This class contains several methods to read/convert pedometer data.