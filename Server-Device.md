# Server Device

At the heart of **HomeKit Bridge** is the server device, it is this device that controls the entire integration.  Because of the limitations of Homebridge, a server can only handle 99 objects but the plugin allows you to create as many servers as you need so you can easily overcome this 99 object limit.

Why is it **objects** rather than **devices**?  Because while to HomeKit everything is a device (technically a service and characteristics but device works too) in Indigo a device is a particular thing and we can use Indigo devices or Indigo action groups for our HomeKit devices, so it is more accurate to refer to the things we add to our HomeKit server as **objects**.

The function of the server is fairly straightforward: when it's running then HomeKit and Indigo can communicate when it comes to the objects linked to that server and when it's not then HomeKit and Indigo cannot talk.  It is important to know that because it allows you to be very creative with your servers.  You could, if you want, have a server that is only controlling your security items (locks, windows, doors, garage door, etc) and use another server (or action group, etc) to turn that server off when you want to secure your house even more.

***
## Server Options

When you first create a server you will first see the server options.  You can switch to this view at any time by changing the **Configure** dropdown box and selecting Server Options.

There isn't much to this, and that is by design.  The intent of this plugin, aside from connecting Indigo and HomeKit, is to make it as simple and as plug-and-play as possible.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-options-beta.png)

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

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-parameters-beta.png)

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

## Including Your Indigo Objects

Before you can use HomeKit you must select what Indigo objects (i.e., devices or action groups) will be passed to HomeKit.  This differs greatly from Homebridge Buddy because there is no option to blanket include everything and choose to only exclude what you don't want.  Now you select what will be controlled through HomeKit.

While this section looks quite simple there is actually quite a bit of things going on behind the scene.  Just this portion of the server configuration was over 18 hours of programming!

You have to primary options for adding Indigo objects, either filling up the server or selecting each one individually.  There are also nuances to the devices you select, they may require customization or another plugin in order to work.

### Adding Objects Individually

While this method gives you the most flexibility and control of your HomeKit devices, it also takes the longest amount of time because each object has to be "defined".  For some this is going to be the most desirable method of adding objects because you control the name and device type that it will be and you aren't bulk adding a lot of devices that you may never use in HomeKit.

When you select the checkbox **Only show objects that are not being sent to HomeKit** you are telling the plugin to hide _any_ object that has been added to _any_ **HomeKit Bridge** server, thus allowing you to only see objects that have yet to be sent to HomeKit.  If you have used a device on _this_ server it will also be automatically hidden as you cannot send the same object twice to HomeKit on the same sever (but you can send the same device across multiple servers).

You may see a suffix on some of the HomeKit device types, these indicate that the device may not be 100% supported.  _Unsupported_ indicates that the HomeKit model defines this device but if you add it then it will appear in Apple's Home app as "Unsupported" and may not appear in other apps at all, while _3rd Party Only_ means that Apples Home app does not support it but it works in other apps such as the non-Apple version of Home and Elgato Eve.

**_Note_** _If your HomeKit device type has "**(Plugin API Restricted)**" that means that the device is part of a plugin that has implemented the Indigo Voice API system and that it only allows you to use one of the listed types for your device.  You will be unable to select any device that the plugin developer has not specified because their device may require certain behaviors that would be unsupported under other device types.  This is **not** a restriction of **HomeKit Bridge**_.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-1-beta.png)

Once added it will appear in the list according to the [sort order you selected](https://github.com/Colorado4Wheeler/HomeKit-Bridge/wiki/Server-Device/_edit#sorting-the-list).

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-2-beta.png)

***Device*** and ***Action***: The device or action you want to add.  If you have Homebridge Buddy installed and have used Wrappers or Aliases, those will show up on the list with a special notation so you can pick them specifically.  In a future release there will be an option to automatically migrate your HBB items into **HomeKit Bridge**.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-6-beta.png)

***HomeKit Name***: The name you want this device to appear as in HomeKit.  You can leave this blank and it will default to the name you use in Indigo.  However, if you are like many folks that give very descriptive names to their Indigo items, you can change that here.  Think of this as the direct replacement for Homebridge Buddy aliases where your "Front Porch Wall Sconce" could now be "Front Porch" in HomeKit.

***HomeKit Type***: Under most circumstances you should leave this at the detected type.  Each type defined in **HomeKit Bridge** has been specifically mapped so that the HomeKit device can control the Indigo object properly.  In future versions you will be able to further define this but for now if you choose an incompatible type then that device won't work in HomeKit and may actually generate errors in **HomeKit Bridge**.  Some obvious exceptions would be that a Light Bulb (dimmer device) could be classified as a Switch (on/off only) or an Outlet (on/off only) if you simply wanted the HomeKit graphic to be different but the core functionality to be the same - these devices are mostly interchangeable.

***Invert On/Off State***: You can invert the on/off state of certain Indigo devices that have an On/Off ability.  This only changes how it appears in HomeKit in that it will show in HomeKit as On when Indigo shows it as Off or Off when Indigo shows it as On.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-7-beta.png)

***Add To HomeKit***: Once you have given a name and type to your device, click this button to add it to the list of objects being sent to HomeKit.

### Adding Objects In Bulk (Fill)

The simplest way to get all of your Indigo devices over to HomeKit is to just use the **Fill** option.  This will add previously unassigned objects to the server until the maximum number of 99 is reached.  This is to say that if you use the **Fill** option when you have four object then it will add 96 more, while if you use it when no objects have been added it will add 99 objects.

Unlike when you add devices individually, adding in bulk means that some things have to be assumed since you aren't answering questions on each addition.  For instance, the device type will always default to what **HomeKit Bridge** detects it should be for the given device, the name will always be the same as what is displayed in Indigo and any devices that cannot be automatically mapped to a HomeKit device will be added but you'll be given a warning that you need to customize those devices and they will appear on the device list with an asterisk (*) as a visual clue.

Once you have added all of your devices you can use the options at the bottom of the page to edit or delete any object added.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-fill-1-beta.png)

### Sorting The List

Once you have added your Indigo objects to the list you may want to edit or audit what is there.  By default your list is sorted by the object name, with each object also having a prefix of the object type.  So "Action: Zed" would appear after "Device: Alpha" because Z comes after A.  You can also sort by type and then name by changing the combobox and have "Action: Zed" appear before "Device: Alpha" because "Action" comes before "Device", this will also put all objects of the same type together on the list.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-3-beta.png)

### Managing The List

If you want to edit or delete any item on the list you simply need to highlight it, select the action you wish to take and click the ***GO*** button.  In order to edit you can only select one object, while deleting allows you to select as many objects as you wish to delete (with standard Mac controls such as CMD-A or CMD-Click available to you).

You can also select to Delete and Exclude an item from the list, which will remove it from the list and exclude it from all **HomeKit Bridge** dialogs for HomeKit devices.  The list of excluded items can be managed via the plugin menu.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-delete-and-exclude-command-beta.png)

Another option you have is to Delete and Hide, which will remove the object from the selection but also remove it from the Action or Device list while this configuration dialog is open, allowing you to do things such as Fill and then hide things you don't want to have and then Fill again to add new items.  Once you save or cancel the dialog that cache is flushed so the items will be available again on subsequent edits.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-delete-and-hide-command-beta.png)

When you edit an object on the list it will gray out the other controls and you will be unable to save the server config until you have completed your edit.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-add-5-beta.png)

You will notice that when you reach the 99 object limit that most of the Include section is grayed out, this is so you cannot add any more objects.  When you edit an object you are actually deleting it entirely and putting yourself back at the 98 object state so everything will no longer be gray, when you save it you'll get the message about the 99 object limit and it will save to the list, sorted in the manner you selected.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-fill-2-beta.png)

Once you have gotten the notice that you have reached the 99 device limit, you will be unable to add any more objects to the server.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/server-include-fill-3-beta.png)