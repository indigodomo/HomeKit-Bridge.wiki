# Characteristics and Services Definitions In HomeKit Bridge

In HomeKit's world, each thing we consider a "device" in Indigo is called a service in HomeKit and each piece of data or action that the service can perform is a characteristic.

What follows is our definition of the services and characteristics that **HomeKit Bridge** implements.

## Services

### Fan Version 2
***Auto Detected***: When speed index is present in attributes

***Required***: [Active](#active)

***Optional***: [CurrentFanState](#currentfanstate) | [TargetFanState](#targetfanstate) | [LockPhysicalControls](#lockphysicalcontrols) | [Name](#name) | [RotationDirection](#rotationdirection) | [RotationSpeed](#rotationspeed) | [SwingMode](#swingmode)

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands
* If device has attribute ***speedIndex*** then Indigo set speed value between 0 and Indigo 100

__Values From__

* Active: ***onState***
* RotationSpeed: ***speedIndex***
* CurrentFanState: ***onState***
* TargetFanState: ***onState***
* LockPhysicalControls: ***TBD***
* Name: ***TBD***
* RotationDirection: ***TBD***
* SwingMode: ***TBD***

***

### Lightbulb
***Auto Detected***: When the device supports on/off and dim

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
### GarageDoorOpener
***Auto Detected***: Very manufacturer specific, IOLinc will look for the model being I/O-Linc Controller (very generic) and the myQ will see if the device is part of com.flyingdiver.indigoplugin.myq

***Required***: [CurrentDoorState](#currentdoorstate) | [TargetDoorState](#targetdoorstate) | [ObstructionDetected](#obstructiondetected)

***Optional***: [LockCurrentState](#lockcurrentstate) | [LockTargetState](#locktargetstate) | [Name](#name)

__Default Behavior__

* If device detected as I/O-Linc and has attribute ***binaryInput1*** then Indigo IO Device set binary input command
* If device detected as myQ then plugin action

__Values From__

* CurrentDoorState: ***binaryInput1***
* TargetDoorState: ***binaryInput1***
* ObstructionDetected: ***doorStatus.Stopped*** or static 0 if I/O-Linc

***
### MotionSensor
***Auto Detected***: When sensor value is in attributes (very generic for now, will dial in with future data)

***Required***: [MotionDetected](#motiondetected)

***Optional***: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Behavior__

* No actions taken as this is a read only device

__Values From__

* MotionDetected: ***onState***
* StatusActive: ***TBD***
* StatusFault: ***TBD***
* StatusTampered: ***onState*** This currently is only mapped when using a Fibaro FGMS001 device, the plugin will find the matching Tilt/Tamper device for the motion sensor and use the ***onState*** of that device to determine the tamper state
* Name: ***TBD***
* StatusLowBattery: ***batteryLevel*** Only when the [plugin preferences](https://github.com/Colorado4Wheeler/HomeKit-Bridge/wiki/Plugin-Preferences#low-battery-warning-) are configured for a battery level and the Indigo device being mapped reports a battery level

***
### Outlet
***Auto Detected***: Loose auto detection based on finding the word "Outlet" in model and lack of dim ability

***Required***: [On](#on) | [OutletInUse](outletinuse)

***Optional***: N/A

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands

__Values From__

* On/Off: ***onState***
* In Use: ***onState*** upon success

***
### LockMechanism
***Auto Detected***: Device is part of the Indigo Zwave lock plugin

***Required***: [LockCurrentState](#lockcurrentstate) | [LockTargetState](#locktargetstate)

***Optional***: [Name](#name)

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off (lock/unlock) commands

__Values From__

* On/Off: ***onState***
* Target: ***onState*** upon success

***
### Switch
***Auto Detected***: When the device supports on/off but not dim

***Required***: [On](#on)

***Optional***: N/A

__Default Behavior__

* If device has attribute ***onState*** then Indigo on/off commands

__Values From__

* On/Off: ***onState***

***
### Thermostat
***Auto Detected***: When the device type is a thermostat

***Required***: [CurrentHeatingCoolingState](#currentheatingcoolingstate) | [TargetHeatingCoolingState](#targetheatingcoolingstate) | [CurrentTemperature](#currenttemperature) | [TargetTemperature](#targettemperature) | [TemperatureDisplayUnits](#temperaturedisplayunits)

***Optional***: [CurrentRelativeHumidity](#currentrelativehumidity) | [TargetRelativeHumidity](#targetrelativehumidity) | [CoolingThresholdTemperature](#coolingthresholdtemperature) | [HeatingThresholdTemperature](#heatingthresholdtemperature) | [Name](#name)

__Default Behavior__

* If server config has set ***Temps shown in*** then convert F to C or show C natively
* If device attribute **hvacMode** then thermostat.setHvacMode
* If device attribute **coolSetPoint** or **heatSetPoint** then custom action to control set points

__Values From__

* Mode: ***hvacMode***
* Set Temp: ***heatSetPoint*** or ***coolSetPoint***

***
## Characteristics

### Active

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([active, inactive])
	readonly = False
	notify = True


***
### Brightness

	value = 0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### ColorTemperature

	value = 140
	maxValue = 500
	minValue = 140
	readonly = False
	notify = True


***
### CoolingThresholdTemperature

	value = 0.0
	maxValue = 35
	minValue = 10
	readonly = False
	notify = True


***
### CurrentDoorState

	value = 0
	maxValue = 4
	minValue = 0
	validValues = [0, 1, 2, 3, 4] ([open, closed, opening, closing, stopped])
	readonly = True
	notify = True


***
### CurrentFanState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([inactive, idle, blowing air])
	readonly = True
	notify = True


***
### CurrentHeatingCoolingState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([off, heat cool])
	readonly = True
	notify = True


***
### CurrentRelativeHumidity

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = True
	notify = True


***
### CurrentTemperature

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = True
	notify = True


***
### HeatingThresholdTemperature

	value = 0.0
	maxValue = 25
	minValue = 0
	readonly = False
	notify = True


***
### Hue

	value = 0.0
	maxValue = 360
	minValue = 0
	readonly = False
	notify = True


***
### LockCurrentState

	value = 0
	maxValue = 3
	minValue = 0
	validValues = [0, 1, 2, 3] ([unsecured, secured, jammed, unknown])
	readonly = True
	notify = True


***
### LockPhysicalControls

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([lock disabled, lock enabled])
	readonly = False
	notify = True


***
### LockTargetState

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([unsecured, secured])
	readonly = False
	notify = True


***
### MotionDetected

	value = False
	validValues = [True, False]
	readonly = True
	notify = False


***
### Name

	value = 
	readonly = False
	notify = False


***
### ObstructionDetected

	value = False
	validValues = [True, False]
	readonly = True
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
### RotationDirection

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([clockwise, counter clockwise])
	readonly = False
	notify = True


***
### RotationSpeed

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### Saturation

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### StatusActive

	value = True
	validValues = [True, False]
	readonly = True
	notify = False


***
### StatusFault

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([no fault, fault])
	readonly = True
	notify = True


***
### StatusLowBattery

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([normal, low])
	readonly = True
	notify = True


***
### StatusTampered

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([not tampered, tampered])
	readonly = True
	notify = True


***
### SwingMode

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([disabled, enabled])
	readonly = False
	notify = True


***
### TargetDoorState

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([open, closed])
	readonly = False
	notify = True


***
### TargetFanState

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([manual, auto])
	readonly = False
	notify = True


***
### TargetHeatingCoolingState

	value = 0
	maxValue = 3
	minValue = 0
	validValues = [0, 1, 2, 3] ([off, heat, cool, auto])
	readonly = False
	notify = True


***
### TargetRelativeHumidity

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### TargetTemperature

	value = 0.0
	maxValue = 35
	minValue = 10
	readonly = False
	notify = True


***
### TemperatureDisplayUnits

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([celsius, fahrenheit])
	readonly = False
	notify = True
