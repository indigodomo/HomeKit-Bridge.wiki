# Plugin Menu Utilities

In addition to the functions that the server provides, there are also additional functions available to you on the plugin menu that help you to manage your **HomeKit Bridge** plugin.

**Index**:
* [Move Items Between Servers](#move-items-between-servers)
* [Managing Excluded Objects](#managing-your-excluded-objects)
* [Advanced Plugin Actions: Migrate From Homebridge Buddy](#migrate-from-homebridge-buddy)

***

## Move Items Between Servers

Because you can run multiple servers you may find yourself needing to move an object between two servers and this utility helps you do that easily without the need for you to recreate your object on the new server and delete it from the old one.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/menu-move-items-between-servers-beta.png)

The use of this function is fairly self explanatory, you select a source and destination server and the list of items on the source are presented so you can select which objects you wish to move, then click Execute when done.

If the destination server already references the object you want to move then it will be noted on the list as being _Unmovable_ and it will remain on the source server.  If the destination server already has an object with the same name as an object you are moving then the list will note _Will Rename_ and that object will have **Copy** (or Copy 2, Copy 3, etc) added to the end of its name to differentiate it from the other device(s) bearing that name.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/menu-move-items-between-servers-screen-beta.png)

***


## Managing Your Excluded Objects

If you have a large Indigo device library or a lot of devices that you just never want to use with HomeKit then this feature allows you to tag any of your devices or action groups as excluded so they never show up in any **HomeKit Bridge** dialog for sending to HomeKit.  Likewise you can use this feature to show objects that you have previously excluded.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/menu-manage-hidden-objects-beta.png)

### Excluding Objects

You can exclude objects in two ways.  One is from the [server configuration using the Delete and Exclude command on the Include list](https://github.com/Colorado4Wheeler/HomeKit-Bridge/wiki/Server-Device#managing-the-list) and the other is to select them here.

Start by selecting the object type you wish to exclude and the list below it will show you the objects that are not yet excluded.  Using standard Mac list controls you can select as many items on the list that you want to exclude and then click Hide These Items.  You will now see your excluded items below.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/manage-hidden-objects-screen-beta.png)

### Including Previously Excluded Objects

Using standard Mac list controls select as many objects as you want and click Include These Items to have them appear in **HomeKit Bridge** dialogs again.  You can use the sort dropdown to change if you want to see them by their Indigo name or by their Indigo type first and then their Indigo name.

***

## Advanced Plugin Actions

### Migrate From Homebridge Buddy

This **Plugin Action** allows for a simple one-click migration for users of Homebridge-Indigo and Homebridge Buddy.  This will read in all devices you have configured directly on the server as well as any Wrapper or Alias devices that are attached to the server and create a **HomeKit Bridge** server with all of the same devices defined as the same alias names and same device types.

This action will run automatically when you start **HomeKit Bridge** the first time if you do not have any **HomeKit Bridge** servers and have Homebridge Buddy servers in your Indigo or a Homebridge-Indigo configuration in your home folder.

This will always create a folder called **HomeKit Bridge** in Indigo and any servers created using this migration method will appear there.

_It should be noted that Homebridge Buddy Alias devices will not migrate since their function is negated by this plugin.  The alias devices will appear in the plugin just as they did in Homebridge Buddy except the plugin will reference the native device rather than the alias.  Once migrated you can remove your alias devices safely._

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/adv-plugin-actions-hbb-migration-beta.png)

Once the migration has completed feel free to edit the server to change device types or alias names on the migrated items.

	HomeKit Bridge                  Migrating from Homebridge Buddy and Homebridge-Indigo to HomeKit Bridge...
	HomeKit Bridge                     Migrating found Homebridge-Indigo configuration
	HomeKit Bridge                        adding 'Armoir' as a lightbulb
	HomeKit Bridge                        adding 'Back Curtains' as a window covering
	HomeKit Bridge                        adding 'Bar' as a lightbulb
	HomeKit Bridge                        adding 'Bedroom Curtains' as a window covering
	HomeKit Bridge                        adding 'Bedroom Deck' as a lightbulb
	HomeKit Bridge                        adding 'Christmas' as a switch
	HomeKit Bridge                        adding 'Curtains' as a window covering
	HomeKit Bridge                        adding 'Entryway' as a lightbulb
	HomeKit Bridge                        adding 'Fireplace' as a lightbulb
	HomeKit Bridge                        adding 'Front Door' as a lock
	HomeKit Bridge                        adding 'Garage Door' as a garage door opener
	HomeKit Bridge                        adding 'Hallway' as a switch
	HomeKit Bridge                        adding 'Kitchen Light' as a lightbulb
	HomeKit Bridge                        adding 'Main Deck' as a lightbulb
	HomeKit Bridge                        adding 'Media Server' as a switch

	...

	HomeKit Bridge                     Migrating Homebridge Buddy server 'Homebridge Wife Server'
	HomeKit Bridge                        adding 'Fireplace' as a lightbulb
	HomeKit Bridge                        adding 'Front Door' as a lock
	HomeKit Bridge                        adding 'Garage Door' as a garage door opener
	HomeKit Bridge                        adding 'Hallway' as a switch
	HomeKit Bridge                        adding 'Kitchen Echo' as a lightbulb
	HomeKit Bridge                        adding 'Kitchen Light' as a lightbulb
	HomeKit Bridge                        adding 'Main Deck' as a lightbulb
	HomeKit Bridge                        adding 'Media Server' as a switch
	HomeKit Bridge                        adding 'My Mail' as a switch
	HomeKit Bridge                        adding 'Office Apple TV' as a lightbulb
	HomeKit Bridge                        adding 'Office Echo' as a lightbulb
	HomeKit Bridge                        adding 'Porch' as a switch
	HomeKit Bridge                        adding 'Rec Room Apple TV' as a lightbulb
	HomeKit Bridge                        adding 'Side Curtains' as a window covering
	HomeKit Bridge                        adding 'Side Deck' as a lightbulb
	HomeKit Bridge                        adding 'Sleeping' as a lightbulb
	HomeKit Bridge                        adding 'Sunset' as a lightbulb
	HomeKit Bridge                        adding 'Theater Lamp' as a lightbulb
	HomeKit Bridge                        adding 'TV' as a switch

	...

	HomeKit Bridge                     Migrating Homebridge Buddy server 'Homebridge Server'
	HomeKit Bridge                        adding 'Vanity' as a lightbulb
	HomeKit Bridge                        adding 'Wolf Switch' as a switch
	HomeKit Bridge                        adding 'Bathroom Fan' as a switch
	HomeKit Bridge                        adding 'Bedroom Entry' as a lightbulb
	HomeKit Bridge                        adding 'Ceiling' as a switch
	HomeKit Bridge                        adding 'Couch Floor' as a lightbulb
	HomeKit Bridge                        adding 'Couch Table' as a lightbulb
	HomeKit Bridge                        adding 'Desk' as a switch
	HomeKit Bridge                        adding 'Dinner Table' as a lightbulb
	HomeKit Bridge                        adding 'Office' as a switch
	HomeKit Bridge                        adding 'Laundry' as a lightbulb
	HomeKit Bridge                        adding 'Master Bath Fan' as a switch
	HomeKit Bridge                        adding 'Motion Bedroom' as a motion sensor
	HomeKit Bridge                        adding 'Motion Office' as a motion sensor
	HomeKit Bridge                        adding 'Motion Guest Suite' as a motion sensor
	HomeKit Bridge                        adding 'Motion Kitchen' as a motion sensor
	HomeKit Bridge                        adding 'Motion TV' as a motion sensor
	HomeKit Bridge                        adding 'Nightstand' as a lightbulb
	HomeKit Bridge                        adding 'Sofa' as a switch

	...
	   
	HomeKit Bridge                  Homebridge Buddy migration has completed, you will find any servers that were created in a folder called 'HomeKit Bridge' in your devices.

You'll notice some devices may have a suffix in parenthesis, this indicates that it's type was determined by something other than the original configuration:
* _assumed_: No type was specified and the plugin couldn't determine the type but it supports being this type
* _autodetected_: No type was specified and the plugin determined that the HomeKit type should be this

You will also see an additional statement below any devices that normally may detect as a particular HomeKit type but that HomeKit type is not yet fully implemented in HomeKit or Homebridge:

     normally 'Kitchen Echo Dot' would be a Speaker but that is not yet supported