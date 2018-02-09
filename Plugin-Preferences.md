# Plugin Preferences

## Log Level

Change this setting to configure which messages will be displayed in the Indigo console log.  Generally **Info** is fine unless you are troubleshooting an issue, in which case you can choose **Debug** for most debug logging or **Thread Debug** for extremely detailed logging.  Note that debug logging will likely include a massive amount of logging that could slow your system down, only use this under extreme circumstances.

## Low Battery Warning %

This allows **HomeKit Bridge** to raise alerts on your HomeKit when a device's battery level falls below this number.  For this alert to occur the Indigo device must utilize a battery and report on its percentage and the HomeKit device must support the alert (i.e., [Motion Sensor](https://github.com/Colorado4Wheeler/HomeKit-Bridge/wiki/HomeKit-Integration#motion-sensor)).  

In this example your HomeKit icon will show an exclamation on the screen indicating there is a problem with the device and when you tap on it for more details it will tell you there is a low battery when your battery falls to 20% or less.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/raw/master/images/plugin-prefs-beta-1.png)