# Services

In HomeKit's world, each thing we consider a "device" in Indigo is called a service in HomeKit and each piece of data or action that the service can perform is a characteristic.

What follows is our definition of the services and characteristics that ***HomeKit Bridge*** implements.

## Services

### Lightbulb
***Required***: [On](#on)

***Optional***: [Brightness](#brightness) | [Hue](#hue) | [Saturation](#saturation) | [Name](#name) | [ColorTemperature](#colortemperature)

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands
* If device has attribute ***brightness*** then Indigo on at 100, Indigo off at 0 and Indigo set brightness between 1 and 99

__Values From__

* On/Off: ***onState***
* Brightness: ***brightness***
* Hue: ***TBD***
* Saturation: ***TBD***
* ColorTemperature: ***TBD***

***
### Outlet
***Required***: [On](#on) | [OutletInUse](outletinuse)

***Optional***: N/A

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands

__Values From__

* On/Off: ***onState***
* In Use: ***onState*** upon success

***
### LockMechanism
***Required***: [LockCurrentState](#lockcurrentstate) | [LockTargetState](#locktargetstate)

***Optional***: [Name](#name)

***Auto Detect Requirement***: Must be part of the Indigo lock Zwave plugin

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off (lock/unlock) commands

__Values From__

* On/Off: ***onState***
* Target: ***onState*** upon success

***
### Switch
***Required***: [On](#on)

***Optional***: N/A

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands

__Values From__

* On/Off: ***onState***

***
## Characteristics

### Active

		value = 0 # inactive
		maxValue = 1
		minValue = 0
		validValues = [0, 1]
		readonly = False
		notify = True

***
### Brightness

		value = 0
		maxValue = 100
		minValue = 0
		minStep = 1
		readonly = False
		notify = True

***
### ColorTemperature
		value = 140
		minValue = 140
		maxValue = 500
		minStep = 1	
		readonly = False
		notify = True	

***
### Hue
		value = 0.0
		maxValue = 360
		minValue = 0
		minStep = 1
		readonly = False
		notify = True

***
### LockCurrentState
		value = 0 # Unsecured [Secured, Jammed, Unknown]
		maxValue = 3
		minValue = 0
		validValues = [0, 1, 2, 3]		
		readonly = True
		notify = True

***
### LockTargetState
		value = 0 # Unsecured [Secured]
		maxValue = 1
		minValue = 0
		validValues = [0, 1]	
		readonly = False
		notify = True	

***
### Name
		value = ""	
		readonly = False
		notify = False

***
### On
		value = False
		validValues = [True, False]
		readonly = False
		notify = False		

***
### OutletInUse
		value = False
		validValues = [True, False]	
		readonly = True
		notify = True		

***
### Saturation
		value = 0.0
		maxValue = 100
		minValue = 0
		minStep = 1
		readonly = False
		notify = True