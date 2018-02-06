# Server Device

At the heart of **HomeKit Bridge** is the server device, it is this device that controls the entire integration.  Because of the limitations of Homebridge, a server can only handle 99 objects but the plugin allows you to create as many servers as you need so you can easily overcome this 99 object limit.

Why is it **objects** rather than **devices**?  Because while to HomeKit everything is a device (technically a service and characteristics but device works too) in Indigo a device is a particular thing and we can use Indigo devices or Indigo action groups for our HomeKit devices, so it is more accurate to refer to the things we add to our HomeKit server as **objects**.

The function of the server is fairly straightforward: when it's running then HomeKit and Indigo can communicate when it comes to the objects linked to that server and when it's not then HomeKit and Indigo cannot talk.  It is important to know that because it allows you to be very creative with your servers.  You could, if you want, have a server that is only controlling your security items (locks, windows, doors, garage door, etc) and use another server (or action group, etc) to turn that server off when you want to secure your house even more.

***
## Server Options

When you first create a server you will first see the server options.  You can switch to this view at any time by changing the **Configure** dropdown box and selecting Server Options.

There isn't much to this, and that is by design.  The intent of this plugin, aside from connecting Indigo and HomeKit, is to make it as simple and as plug-and-play as possible.

### Prefix

The prefix is a name that will be added to the front of your HomeKit accessories.  So if you were to give your Indigo object an alias of "Bedroom" and you have a prefix of "Cottage" then it will appear in HomeKit as "Cottage Bedroom".  

This can be handy when you utilize multiple **HomeKit Bridge** server devices for HomeKit because it allows you to see, at a glance, which device belongs to which server.  Given the above example you could give your security server a prefix of SEC so when you look at HomeKit you can easily identify the security devices.

This is not required and, generally, most people leave this blank.

### Auto Start

If you are a refugee from Homebridge Buddy then you know that an HBB server could still be running even if HBB itself was disabled in Indigo.  The reason was because in HBB the HomeKit integration was limited by what can be done with the Indigo API.  Now that there is a dedicated API for HomeKit and it only runs when **HomeKit Bridge** is running in Indigo, your servers will only run when **HomeKit Bridge** is running.  This checkbox lets you decide if you want this server to automatically start when you start the **HomeKit Bridge** plugin.  The default is to have this setting enabled.

Why would you not enable this?  One application would be if you are testing a particular server and need the others to not start while you do your test.  Another could be, again, the security example above where the security items never start automatically and are only started when an Indigo trigger or HomeKit Automation occurs.

***

## Advanced Server Parameters

Under normal circumstances you will likely not do anything in this section, but if you are an advanced user or if you are experiencing issues with **HomeKit Bridge** then you may want or need to change these values.

The values in this section directly impact the Homebridge service that links HomeKit to Indigo.

By default all settings are automatically created.  **HomeKit Bridge** will verify that no other service on the Mac running Indigo is using the ports we want to use (and if a port is in use it will keep trying new ports until an available port is found) and that no other **HomeKit Bridge** Server nor Homebridge Buddy server is wanting to use a particular port or username.

### Override Automatic Settings

When you check this box you are able to manually specify the three primary settings that enable communication with HomeKit.  Any time you change these settings manually the service will automatically save and restart.

***It is important to note that changing the user or port will likely result in your HomeKit app not being able to communicate with Indigo any longer, requiring you to remove the HomeKit server from your HomeKit app and re-adding it.  Once this occurs it cannot be undone, if HomeKit loses connection because you changed these settings and then you change them back, HomeKit almost never recovers.***

### HB User

This is the user name that Homebridge will use when HomeKit wants to log into it.  The reason why you are given the ability to edit this is because there are rare circumstances where you might remove your server from HomeKit and it no longer shows up as being available again.  Changing this username, even by a single character, will prime HomeKit to be able to discover the server again.  Don't ask why, it just works this way.

The value of this field must be HEX (0 through 9, A through F) with every two characters separated by a colon.

### HB Port

This is the port that Homebridge will broadcast and listen on.  It is, for all intents and purposes, a web server built into Homebridge and HomeKit knows how to find it.

Changing this will almost always sever your connection between HomeKit and Homebridge, you should only change it if there is no other choice.

### HB Callback

When a change happens in Indigo we have to notify HomeKit of this change.  Rather than wait for Homebridge to "phone home" to Indigo to see if anything changes, **HomeKit Bridge** instead will send a request to Homebridge using this port number to force Homebridge to update HomeKit with the new information.

The only reason this is editable is that there may be a rare circumstance when **HomeKit Bridge** didn't properly detect an available port and this needs to be changed manually.  Changing this should not negatively impact your integration.

***