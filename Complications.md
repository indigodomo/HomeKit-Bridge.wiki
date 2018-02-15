# Complications

Complications are complex device configurations that create multiple HomeKit devices where just a single Indigo device exists.  For example, a thermostat in HomeKit will show the temperature but not the status of the fan, so a second HomeKit device is required to show the fan status.

You can mimic a complication by disabling them in the plugin preferences and adding a normally complicated device to an unrelated HomeKit type.  For instance, if you add your thermostat to HomeKit as a fan it will know to use the fan details for the HomeKit device rather than any other attribute.  The complication simply makes it automatic.

## Enabling and Disabling

By default Complications are enabled to make it easier on the end user.  Instead of adding a thermostat, for example, and then having to read the documentation or ask on the forums about where to see the fan, it will just automatically add both when a thermostat is selected from the object list.  

You can enable or disable this behavior in the plugin preferences.  You can also leave the behavior enabled and turn off the dialogs if you have a lot of devices with complications and don't want to be reminded about adding a complication.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/raw/master/images/plugin-prefs-beta-1.png)

## Adding A Complicated Object

When you select an object that has complications and the behavior is enabled in the plugin preferences, the plugin will automatically detect the complication based on the type of device.  

For instance when you choose a thermostat device:

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/raw/master/images/complications-dialog-beta-1.png)

You see that the complication is going to add two devices instead of one.  They both will have the same alias name that you specify but, in this case, the fan device will have "(Fan)" appended to the name so you can tell the difference between the two.  The suffix cannot be changed at this time.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/raw/master/images/complications-dialog-beta-2.png)

If your complication is going to mean that you have more than the maximum 99 devices on your HomeKit server you will get a warning about this as well:

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/raw/master/images/complications-dialog-beta-3.png)

In which case you will be unable to use the complication but the object will be added as if there were no complications.

## Deleting Complications

Complications are tied together, if you delete one component of the complication you will remove all of them.  So, using our example, if you remove the fan device it will also remove the thermostat and vice versa.