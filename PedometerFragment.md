It is used to show the pedometer data in VitalSigns-Watch.

The BLE connection related operation is implemented in MainActivity, and the fragment calls these operation via an interface, OnPedometerFragmentListener.

## OnPedometerFragmentListener

This interface contains four methods.

### _ArrayList<BlePedometerData> onGetPedometerData()_

This method is called when the fragment needs to get pedometer data from VitalSigns-Watch via BLE.

### _void onConnectionFirst()_

This method is called when the fragment is shown without BLE connection established.

### _int onGetTodayStep()_

This method is called when the fragment needs to update total steps today. In current design, it should be called every every second in _mUpdateTodayStepRunnable_.

### _onGetLooper()_

This method is used to get the looper for all handlers in the fragment.

### _onResetPedometerData()_

This method is called when the button "RESET DATA ON WATCH" is clicked. This method is implemented in MainActivity, and it calls _mDemoBle.resetPedometerData()_ to send a BLE command to watch to reset pedometer data.
