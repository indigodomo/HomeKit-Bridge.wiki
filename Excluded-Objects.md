# Managing Your Excluded Objects

If you have a large Indigo device library or a lot of devices that you just never want to use with HomeKit then this feature allows you to tag any of your devices or action groups as excluded so they never show up in any **HomeKit Bridge** dialog for sending to HomeKit.  Likewise you can use this feature to show objects that you have previously excluded.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/menu-manage-hidden-objects-beta.png)

## Excluding Objects

You can exclude objects in two ways.  One is from the [server configuration using the Delete and Exclude command on the Include list](https://github.com/Colorado4Wheeler/HomeKit-Bridge/wiki/Server-Device#managing-the-list) and the other is to select them here.

Start by selecting the object type you wish to exclude and the list below it will show you the objects that are not yet excluded.  Using standard Mac list controls you can select as many items on the list that you want to exclude and then click Hide These Items.  You will now see your excluded items below.

![](https://github.com/Colorado4Wheeler/HomeKit-Bridge/blob/master/images/manage-hidden-objects-screen-beta.png)

## Including Previously Excluded Objects

Using standard Mac list controls select as many objects as you want and click Include These Items to have them appear in **HomeKit Bridge** dialogs again.  You can use the sort dropdown to change if you want to see them by their Indigo name or by their Indigo type first and then their Indigo name.