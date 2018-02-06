# Server Device

At the heart of HomeKit Bridge is the server device, it is this device that controls the entire integration.  Because of the limitations of Homebridge, a server can only handle 99 objects but the plugin allows you to create as many servers as you need so you can easily overcome this 99 object limit.

Why is it **objects** rather than **devices**?  Because while to HomeKit everything is a device (technical a service and characteristics) in Indigo a device is a particular thing and we can use Indigo devices or Indigo action groups for our HomeKit devices, so it is more accurate to refer to the things we add to our HomeKit server as **objects**.

The function of the server is fairly straightforward: when it's running then HomeKit and Indigo can communicate when it comes to the objects linked to that server and when it's not then HomeKit and Indigo cannot talk.  It is important to know that because it allows you to be very creative with your servers.  You could, if you want, have a server that is only controlling your security items (locks, windows, doors, garage door, etc) and use another server (or action group, etc) to turn that server off when you want to secure your house even more.

