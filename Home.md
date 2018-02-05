# HomeKit Bridge

The HomeKit Bridge is a plugin for the [Indigo home automation software](http://www.indigodomo.com) (v7.0 or better) that publishes Indigo devices and action groups to HomeKit via a localized version of Homebridge that is packaged with the plugin.  This is a collaboration between [Colorado4Wheeler](http://forums.indigodomo.com/viewforum.php?f=192) writing the Indigo integration and RESTful API and [Webdeck](http://forums.indigodomo.com/viewforum.php?f=191) writing the Homebridge integration.

## Replaces Homebridge Buddy

This can be considered the second generation of both [Homebridge-Indigo](https://www.npmjs.com/package/homebridge-indigo) by Webdeck and [Homebridge Buddy](https://github.com/Colorado4Wheeler/Homebridge) by C4W as both have been completely rewritten for this new plugin.

Homebridge Buddy started out as a plugin that allows you to manage your Homebridge-Indigo implementation because manipulating the configuration files can be a cumbersome process.  It became clear that many people were having difficulty manually implementing Homebridge and Homebridge-Indigo so the Indigo devs asked C4W and Webdeck to come up with a way to simplify the entire HomeKit integration.

What resulted was a somewhat bulky application that did both jobs, incorporating a localized version of Homebridge and being able to manage that version as well as a full Homebridge-Indigo installation.  One of the problems is that the plugin was designed to manage configuration files, not host a server and this resulted in some stability issues (that have mostly been resolved now).

This next generation learns from the mistakes of Homebridge Buddy while also releasing Homebridge-Indigo from the restrictions it had in using the native Indigo API that required Webdeck to manually code each HomeKit device type and being able to not support many Indigo devices.

In HomeKit Bridge every HomeKit device will be supported and mappable to Indigo.  The result is a plugin that runs on 90% less memory, uses 1/10th of the CPU and is more stable while providing significantly more functionality.

Wrappers and Aliases will no longer be a part of this plugin and will be picked up in another existing plugin.  Details on that will be made available when the other plugin is ready for release.