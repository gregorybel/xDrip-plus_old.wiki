Required:
* xDrip+ installed
* PIN code from Blucon
* Blucon placed on top of Libre Sensor

To do:
* Unpair Blucon from Android via Settings
`-> Connected Devices -> Bluetooth -> BLU00XXX -> Forget`
* Download and install latest version from https://github.com/NightscoutFoundation/xDrip/releases
* Install xDrip+ and Open App
* Accept all app prompts
* Make sure that Blucon is on top of sensor
* Press reset on blucon
* In the top left "burger" menu, open Bluetooth Scan and Scan for BLU00XXX device
* Once found select it and enter PIN (PIN can be found on the side of the Blucon device)
* xDrip+ should ask to start sensor, if not select Start Sensor from top left "burger" menu. Select the time/date you attached the sensor when asked.
* Your Blucon should now be linked with your phone, you will now need to wait between 10 and 15 minutes.
* After 2 BG readings from Blucon, xDrip+ will ask you to enter a calibrated value (blood prick).
* Enter this now.

xdrip Bluetooth optimisations (`Less Common Settings -> Bluetooth settings`) select only:
* Turn Bluetooth ON
* Bluetooth watchdog


Plugins (`Less Common Settings -> Advanced Calibration`)
* Enable datricsae (under Calibration plugin)
* and if you want [EXPERIMETAL] Non-fixed Libre slopes

Regarding battery: 
* best is simply to exchange it together with the sensor 
* Low battery will be detected and we suggest then changing it as soon as possible. Detection is still not perfect

Credits to: @StoneISStephan and @gregorybel