![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/logo-c-beta.png)

# HomeKit Bridge

**HomeKit Bridge** is a plugin for the [Indigo home automation software](http://www.indigodomo.com) (v7.0 or better) that publishes Indigo devices and action groups to HomeKit via a localized version of Homebridge that is packaged with the plugin.  This is a collaboration between [Colorado4Wheeler](http://forums.indigodomo.com/viewforum.php?f=192) writing the Indigo integration and RESTful API and [Webdeck](http://forums.indigodomo.com/viewforum.php?f=191) writing the Homebridge integration.

## Philosophy

The underlying driving philosophy behind **HomeKit Bridge** is that if it can be done in Indigo then it can be done in HomeKit.  The reason is simple: HomeKit does far less than Indigo and supports far fewer devices overall.  If, through Homebridge Buddy, we can shoehorn complex devices into a simple dimmer control in HomeKit then we can do just about anything.

When you consider all of the various Homebridge add-ons that are available, they are all simply creating stock HomeKit devices with custom information.  Want to control Sonos?  It's a few Switch devices doing this task or that.  Want the weather?  It's a few temperature and humidity devices pulling from Weather Underground.  **HomeKit Bridge** will do the same thing when needed, but the most important concept is that if it **CAN** be done natively then it ***WILL*** be done natively - there is a fan in Indigo and there is a fan in HomeKit, that's a direct native control that can be done.

This is why this plugin is 100% server and nothing else.  It won't be wrappers.  It won't be aliases.  It won't be add-ons.  It will do this one task and do it well.

## What About Back Feeding?

There is a [thread on the Indigo forums](http://forums.indigodomo.com/viewtopic.php?p=152359#p152359) that asked about having devices that HomeKit supports but Indigo does not somehow back feed into Indigo.  This isn't really possible because our "Indigo Accessory" can only talk to what we publish, but we can create automation in HomeKit and that means we can manipulate devices that we then create in Indigo.  

Let's say you have an Ajax Sensor that is natively supported in HomeKit.  Well, create a generic sensor in Indigo then use HomeKit's automation ability to match each setting of the Ajax to the concocted Indigo device.

## Replaces Homebridge Buddy

This can be considered the second generation of both [Homebridge-Indigo](https://www.npmjs.com/package/homebridge-indigo) by Webdeck and [Homebridge Buddy](https://github.com/Colorado4Wheeler/Homebridge) by C4W as both have been completely rewritten for this new plugin.

Homebridge Buddy started out as a plugin that allows you to manage your Homebridge-Indigo implementation because manipulating the configuration files can be a cumbersome process.  It became clear that many people were having difficulty manually implementing Homebridge and Homebridge-Indigo so the Indigo devs asked C4W and Webdeck to come up with a way to simplify the entire HomeKit integration.

What resulted was a somewhat bulky application that did both jobs, incorporating a localized version of Homebridge and being able to manage that version as well as a full Homebridge-Indigo installation.  One of the problems is that the plugin was designed to manage configuration files, not host a server and this resulted in some stability issues (that have mostly been resolved now).

This next generation learns from the mistakes of Homebridge Buddy while also releasing Homebridge-Indigo from the restrictions it had in using the native Indigo API that required Webdeck to manually code each HomeKit device type and being able to not support many Indigo devices.

In HomeKit Bridge every HomeKit device will be supported and mappable to Indigo.  The result is a plugin that runs on 90% less memory, uses 1/10th of the CPU and is more stable while providing significantly more functionality.

Wrappers and Aliases will no longer be a part of this plugin and will be picked up in another existing plugin.  Details on that will be made available when the other plugin is ready for release.