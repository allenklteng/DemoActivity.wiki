It is used to show the sleep monitor data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, OnSleepMonitorFragmentListener.

## OnSleepMonitorFragmentListener

This interface contains four methods.

### _ArrayList<BleSleepData> onGetSleepMonitorData()_

This method is called when the fragment needs to get sleep monitor data from VitalSigns-Watch via BLE.

### _void onConnectionFirst()_

This method is called when the fragment is shown without BLE connection established.

### _Looper onGetLooper()_

This method is used to get the looper for all handlers in the fragment.

### _onResetSleepData()_

This method is called when the button "RESET DATA ON WATCH" is clicked. This method is implemented in MainActivity, and it calls _mDemoBle.resetSleepMonitorData()_ to send a BLE command to watch to reset sleep monitor data.
