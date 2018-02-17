# Model Reference For Indigo to HomeKit Integration

In HomeKit's world, each thing we consider a "device" in Indigo is called a service in HomeKit and each piece of data or action that the service can perform is a characteristic.

What follows is our definition of the [Services](#services) and [Characteristics](#characteristics) that **HomeKit Bridge** implements.

***
## Services

**Index**: [ContactSensor](#contactsensor) | [Fanv2](#fanv2) | [GarageDoorOpener](#garagedooropener) | [Lightbulb](#lightbulb) | [LockMechanism](#lockmechanism) | [Microphone](#microphone) | [MotionSensor](#motionsensor) | [Outlet](#outlet) | [Speaker](#speaker) | [Switch](#switch) | [Thermostat](#thermostat)

***

### ContactSensor

**Device**: Contact Sensor

**Required**: [ContactSensorState](#contactsensorstate)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* ContactSensorState: **binaryOutput1** (MultiIODevice) | **Calculated** (invertedOnState) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Fanv2

**Device**: Fan Version 2

**Required**: [Active](#active)

**Optional**: [LockPhysicalControls](#lockphysicalcontrols) | [Name](#name) | [RotationDirection](#rotationdirection) | [RotationSpeed](#rotationspeed) | [CurrentFanState](#currentfanstate) | [SwingMode](#swingmode) | [TargetFanState](#targetfanstate)

__Default Indigo Values__:

* Active: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* LockPhysicalControls: **TBD**
* Name: **TBD**
* RotationDirection: **TBD**
* RotationSpeed: **speedLevel** (SpeedControlDevice) | **brightness** (DimmerDevice)
* CurrentFanState: **TBD**
* SwingMode: **TBD**
* TargetFanState: **TBD**


***
### GarageDoorOpener

**Device**: Garage Door Opener

**Required**: [ObstructionDetected](#obstructiondetected) | [TargetDoorState](#targetdoorstate) | [CurrentDoorState](#currentdoorstate)

**Optional**: [LockTargetState](#locktargetstate) | [Name](#name) | [LockCurrentState](#lockcurrentstate)

__Default Indigo Values__:

* ObstructionDetected: **TBD**
* TargetDoorState: **binaryInput1** (MultiIODevice) | **onState** (all)
* CurrentDoorState: **binaryInput1** (MultiIODevice) | **onState** (all)
* LockTargetState: **TBD**
* Name: **TBD**
* LockCurrentState: **TBD**


***
### Lightbulb

**Device**: Lightbulb

**Required**: [On](#on)

**Optional**: [Hue](#hue) | [Saturation](#saturation) | [ColorTemperature](#colortemperature) | [Name](#name) | [Brightness](#brightness)

__Default Indigo Values__:

* On: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **status.disconnected** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker) | **fanIsOn** (ThermostatDevice)
* Hue: **TBD**
* Saturation: **TBD**
* ColorTemperature: **TBD**
* Name: **TBD**
* Brightness: **speedLevel** (SpeedControlDevice) | **volume** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker) | **brightness** (DimmerDevice)


***
### LockMechanism

**Device**: Lock Mechanism

**Required**: [LockTargetState](#locktargetstate) | [LockCurrentState](#lockcurrentstate)

**Optional**: [Name](#name)

__Default Indigo Values__:

* LockTargetState: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* LockCurrentState: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* Name: **TBD**


***
### Microphone

**Device**: Microphone

**Required**: [Mute](#mute)

**Optional**: [Volume](#volume) | [Name](#name)

__Default Indigo Values__:

* Mute: **onState** (all) | **status.disconnected** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Volume: **brightness** (all) | **volume** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Name: **TBD**


***
### MotionSensor

**Device**: Motion Sensor

**Required**: [MotionDetected](#motiondetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* MotionDetected: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Outlet

**Device**: Outlet

**Required**: [On](#on) | [OutletInUse](#outletinuse)

**Optional**: None

__Default Indigo Values__:

* On: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* OutletInUse: **Calculated** (inuse)


***
### Speaker

**Device**: Speaker

**Required**: [Mute](#mute)

**Optional**: [Volume](#volume) | [Name](#name)

__Default Indigo Values__:

* Mute: **onState** (all) | **status.disconnected** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Volume: **brightness** (all) | **volume** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Name: **TBD**


***
### Switch

**Device**: Switch

**Required**: [On](#on)

**Optional**: None

__Default Indigo Values__:

* On: **binaryOutput1** (MultiIODevice) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)


***
### Thermostat

**Device**: Thermostat

**Required**: 

**Optional**: None

__Default Indigo Values__:



***


## Characteristics

**Index**: [Active](#active) | [Brightness](#brightness) | [ColorTemperature](#colortemperature) | [ContactSensorState](#contactsensorstate) | [CoolingThresholdTemperature](#coolingthresholdtemperature) | [CurrentDoorState](#currentdoorstate) | [CurrentFanState](#currentfanstate) | [CurrentHeatingCoolingState](#currentheatingcoolingstate) | [CurrentRelativeHumidity](#currentrelativehumidity) | [CurrentTemperature](#currenttemperature) | [HeatingThresholdTemperature](#heatingthresholdtemperature) | [Hue](#hue) | [LockCurrentState](#lockcurrentstate) | [LockPhysicalControls](#lockphysicalcontrols) | [LockTargetState](#locktargetstate) | [MotionDetected](#motiondetected) | [Mute](#mute) | [Name](#name) | [ObstructionDetected](#obstructiondetected) | [On](#on) | [OutletInUse](#outletinuse) | [RotationDirection](#rotationdirection) | [RotationSpeed](#rotationspeed) | [Saturation](#saturation) | [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusLowBattery](#statuslowbattery) | [StatusTampered](#statustampered) | [SwingMode](#swingmode) | [TargetDoorState](#targetdoorstate) | [TargetFanState](#targetfanstate) | [TargetHeatingCoolingState](#targetheatingcoolingstate) | [TargetRelativeHumidity](#targetrelativehumidity) | [TargetTemperature](#targettemperature) | [TemperatureDisplayUnits](#temperaturedisplayunits) | [Volume](#volume)

***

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
### ContactSensorState

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([contact detected, contact not detected])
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
### Mute

	value = False
	validValues = [True, False]
	readonly = False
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


***
### Volume

	value = 0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True
