# Model Reference For Indigo to HomeKit Integration

In HomeKit's world, each thing we consider a "device" in Indigo is called a service in HomeKit and each piece of data or action that the service can perform is a characteristic.

What follows is our definition of the [Services](#services) and [Characteristics](#characteristics) that **HomeKit Bridge** implements.

***
## Services

**Index**: [AirPurifier](#airpurifier) | [AirQualitySensor](#airqualitysensor) | [BatteryService](#batteryservice) | [CameraRTPStreamManagement](#camerartpstreammanagement) | [CarbonDioxideSensor](#carbondioxidesensor) | [CarbonMonoxideSensor](#carbonmonoxidesensor) | [ContactSensor](#contactsensor) | [Door](#door) | [Doorbell](#doorbell) | [Fan](#fan) | [Fanv2](#fanv2) | [Faucet](#faucet) | [FilterMaintenance](#filtermaintenance) | [GarageDoorOpener](#garagedooropener) | [HeaterCooler](#heatercooler) | [HumidifierDehumidifier](#humidifierdehumidifier) | [HumiditySensor](#humiditysensor) | [IrrigationSystem](#irrigationsystem) | [LeakSensor](#leaksensor) | [LightSensor](#lightsensor) | [Lightbulb](#lightbulb) | [LockMechanism](#lockmechanism) | [Microphone](#microphone) | [MotionSensor](#motionsensor) | [OccupancySensor](#occupancysensor) | [Outlet](#outlet) | [PlaybackDeviceService](#playbackdeviceservice) | [SecuritySystem](#securitysystem) | [Slat](#slat) | [SmokeSensor](#smokesensor) | [Speaker](#speaker) | [StatelessProgrammableSwitch](#statelessprogrammableswitch) | [Switch](#switch) | [TemperatureSensor](#temperaturesensor) | [Thermostat](#thermostat) | [Valve](#valve) | [Window](#window) | [WindowCovering](#windowcovering)

***

### AirPurifier

**Device**: Air Purifier

**Required**: [Active](#active) | [TargetAirPurifierState](#targetairpurifierstate) | [CurrentAirPurifierState](#currentairpurifierstate)

**Optional**: [LockPhysicalControls](#lockphysicalcontrols) | [RotationSpeed](#rotationspeed) | [Name](#name) | [SwingMode](#swingmode)

__Default Indigo Values__:

* Active: **onState** (all)
* TargetAirPurifierState: **onState** (all)
* CurrentAirPurifierState: **onState** (all)
* LockPhysicalControls: **TBD**
* RotationSpeed: **brightness** (all)
* Name: **TBD**
* SwingMode: **TBD**


***
### AirQualitySensor

**Device**: Air Quality Sensor

**Required**: [AirQuality](#airquality)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [CarbonMonoxideLevel](#carbonmonoxidelevel) | [Name](#name) | [OzoneDensity](#ozonedensity) | [StatusTampered](#statustampered) | [StatusLowBattery](#statuslowbattery) | [NitrogenDioxideDensity](#nitrogendioxidedensity) | [CarbonDioxideLevel](#carbondioxidelevel) | [VOCDensity](#vocdensity) | [PM2_5Density](#pm2_5density) | [SulphurDioxideDensity](#sulphurdioxidedensity) | [PM10Density](#pm10density)

__Default Indigo Values__:

* AirQuality: **sensorValue** (SensorDevice) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **onState** (all)
* StatusFault: **TBD**
* CarbonMonoxideLevel: **TBD**
* Name: **TBD**
* OzoneDensity: **TBD**
* StatusTampered: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)
* NitrogenDioxideDensity: **TBD**
* CarbonDioxideLevel: **TBD**
* VOCDensity: **TBD**
* PM2_5Density: **TBD**
* SulphurDioxideDensity: **TBD**
* PM10Density: **TBD**


***
### BatteryService

**Device**: Battery Service (3rd Party and Siri Only)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [BatteryLevel](#batterylevel) | [ChargingState](#chargingstate) | [StatusLowBattery](#statuslowbattery)

**Optional**: [Name](#name)

__Default Indigo Values__:

* BatteryLevel: **batteryLevel** (all)
* ChargingState: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)
* Name: **TBD**


***
### CameraRTPStreamManagement

**Device**: Camera RTP Stream

**Notes**: Only supported for SecuritySpy and Blue Iris Indigo devices currently

**Required**: [SelectedRTPStreamConfiguration](#selectedrtpstreamconfiguration) | [SetupEndpoints](#setupendpoints) | [SupportedAudioStreamConfiguration](#supportedaudiostreamconfiguration) | [StreamingStatus](#streamingstatus) | [SupportedVideoStreamConfiguration](#supportedvideostreamconfiguration) | [SupportedRTPConfiguration](#supportedrtpconfiguration)

**Optional**: [Name](#name)

__Default Indigo Values__:

* SelectedRTPStreamConfiguration: **Calculated** (rtpstream)
* SetupEndpoints: **Calculated** (endpoints)
* SupportedAudioStreamConfiguration: **Calculated** (audio)
* StreamingStatus: **Calculated** (streamstatus)
* SupportedVideoStreamConfiguration: **Calculated** (video)
* SupportedRTPConfiguration: **Calculated** (rtp)
* Name: **TBD**


***
### CarbonDioxideSensor

**Device**: Carbon Dioxide (CO2) Sensor

**Required**: [CarbonDioxideDetected](#carbondioxidedetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [Name](#name) | [StatusLowBattery](#statuslowbattery) | [StatusTampered](#statustampered) | [CarbonDioxideLevel](#carbondioxidelevel) | [CarbonDioxidePeakLevel](#carbondioxidepeaklevel)

__Default Indigo Values__:

* CarbonDioxideDetected: **onState** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)
* StatusTampered: **TBD**
* CarbonDioxideLevel: **sensorValue** (SensorDevice) | **brightness** (DimmerDevice)
* CarbonDioxidePeakLevel: **TBD**


***
### CarbonMonoxideSensor

**Device**: Carbon Monoxide (CO) Sensor

**Required**: [CarbonMonoxideDetected](#carbonmonoxidedetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [CarbonMonoxideLevel](#carbonmonoxidelevel) | [Name](#name) | [StatusLowBattery](#statuslowbattery) | [StatusTampered](#statustampered) | [CarbonMonoxidePeakLevel](#carbonmonoxidepeaklevel)

__Default Indigo Values__:

* CarbonMonoxideDetected: **onState** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* CarbonMonoxideLevel: **sensorValue** (SensorDevice) | **brightness** (DimmerDevice)
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)
* StatusTampered: **TBD**
* CarbonMonoxidePeakLevel: **TBD**


***
### ContactSensor

**Device**: Contact Sensor

**Required**: [ContactSensorState](#contactsensorstate)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* ContactSensorState: **Calculated** (invertedOnState) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Door

**Device**: Door

**Required**: [CurrentPosition](#currentposition) | [TargetPosition](#targetposition) | [PositionState](#positionstate)

**Optional**: [HoldPosition](#holdposition) | [ObstructionDetected](#obstructiondetected) | [Name](#name)

__Default Indigo Values__:

* CurrentPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* TargetPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* PositionState: **TBD**
* HoldPosition: **TBD**
* ObstructionDetected: **TBD**
* Name: **TBD**


***
### Doorbell

**Device**: Doorbell (Experimental & Unsupported)

**Notes**: This service is completely experimental as it relies on an undocumented HomeKit method that is still being decoded, consider this unusable until further notice and only appears in the plugin for development testing

**Required**: [ProgrammableSwitchEvent](#programmableswitchevent)

**Optional**: [Volume](#volume) | [Name](#name) | [Brightness](#brightness)

__Default Indigo Values__:

* ProgrammableSwitchEvent: **onState** (all)
* Volume: **TBD**
* Name: **TBD**
* Brightness: **brightness** (all)


***
### Fan

**Device**: Fan (Original)

**Notes**: This fan acts pretty much just like the Fanv2, except it has fewer capabilities.  There may be reasons to hold on to it and that may become apparent in the future but consider this a device that may be depreciated and may not be included in future versions.

**Required**: [On](#on)

**Optional**: [RotationDirection](#rotationdirection) | [Name](#name) | [RotationSpeed](#rotationspeed)

__Default Indigo Values__:

* On: **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **binaryOutput1** (MultiIODevice) | **onState** (all) | **Calculated** (SenseMeFanToggle) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* RotationDirection: **TBD**
* Name: **TBD**
* RotationSpeed: **speedLevel** (SpeedControlDevice) | **Calculated** (SenseMeFanSpeed) | **brightness** (DimmerDevice)


***
### Fanv2

**Device**: Fan

**Required**: [Active](#active)

**Optional**: [LockPhysicalControls](#lockphysicalcontrols) | [Name](#name) | [RotationDirection](#rotationdirection) | [RotationSpeed](#rotationspeed) | [CurrentFanState](#currentfanstate) | [SwingMode](#swingmode) | [TargetFanState](#targetfanstate)

__Default Indigo Values__:

* Active: **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **binaryOutput1** (MultiIODevice) | **onState** (all) | **Calculated** (SenseMeFanToggle) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* LockPhysicalControls: **TBD**
* Name: **TBD**
* RotationDirection: **TBD**
* RotationSpeed: **speedLevel** (SpeedControlDevice) | **Calculated** (SenseMeFanSpeed) | **brightness** (DimmerDevice)
* CurrentFanState: **TBD**
* SwingMode: **TBD**
* TargetFanState: **TBD**


***
### Faucet

**Device**: Faucet (3rd Party and Siri Only)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [Active](#active)

**Optional**: [StatusFault](#statusfault) | [Name](#name)

__Default Indigo Values__:

* Active: **onState** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusFault: **TBD**
* Name: **TBD**


***
### FilterMaintenance

**Device**: Filter Maintenance (3rd Party and Siri Only)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [FilterChangeIndication](#filterchangeindication)

**Optional**: [ResetFilterIndication](#resetfilterindication) | [FilterLifeLevel](#filterlifelevel)

__Default Indigo Values__:

* FilterChangeIndication: **onState** (all)
* ResetFilterIndication: **Calculated** (deReplaceFilter)
* FilterLifeLevel: **brightness** (all) | **sensorValue** (SensorDevice)


***
### GarageDoorOpener

**Device**: Garage Door Opener

**Required**: [ObstructionDetected](#obstructiondetected) | [TargetDoorState](#targetdoorstate) | [CurrentDoorState](#currentdoorstate)

**Optional**: [LockTargetState](#locktargetstate) | [Name](#name) | [LockCurrentState](#lockcurrentstate)

__Default Indigo Values__:

* ObstructionDetected: **TBD**
* TargetDoorState: **binaryInput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **onState** (all)
* CurrentDoorState: **binaryInput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **onState** (all)
* LockTargetState: **TBD**
* Name: **TBD**
* LockCurrentState: **TBD**


***
### HeaterCooler

**Device**: Heater / Cooler

**Required**: [Active](#active) | [CurrentHeaterCoolerState](#currentheatercoolerstate) | [TargetHeaterCoolerState](#targetheatercoolerstate) | [CurrentTemperature](#currenttemperature)

**Optional**: [LockPhysicalControls](#lockphysicalcontrols) | [Name](#name) | [RotationSpeed](#rotationspeed) | [SwingMode](#swingmode) | [HeatingThresholdTemperature](#heatingthresholdtemperature) | [TemperatureDisplayUnits](#temperaturedisplayunits) | [CoolingThresholdTemperature](#coolingthresholdtemperature)

__Default Indigo Values__:

* Active: **onState** (all)
* CurrentHeaterCoolerState: **Calculated** (thermHVACMode)
* TargetHeaterCoolerState: **Calculated** (thermHVACMode)
* CurrentTemperature: **Calculated** (thermTemperature)
* LockPhysicalControls: **TBD**
* Name: **TBD**
* RotationSpeed: **speedLevel** (SpeedControlDevice) | **brightness** (DimmerDevice)
* SwingMode: **TBD**
* HeatingThresholdTemperature: **TBD**
* TemperatureDisplayUnits: **Calculated** (serverCorFSetting)
* CoolingThresholdTemperature: **TBD**


***
### HumidifierDehumidifier

**Device**: Humidifier / Dehumidifier

**Required**: [Active](#active) | [CurrentHumidifierDehumidifierState](#currenthumidifierdehumidifierstate) | [TargetHumidifierDehumidifierState](#targethumidifierdehumidifierstate) | [CurrentRelativeHumidity](#currentrelativehumidity)

**Optional**: [LockPhysicalControls](#lockphysicalcontrols) | [Name](#name) | [RotationSpeed](#rotationspeed) | [RelativeHumidityHumidifierThreshold](#relativehumidityhumidifierthreshold) | [SwingMode](#swingmode) | [RelativeHumidityDehumidifierThreshold](#relativehumiditydehumidifierthreshold) | [WaterLevel](#waterlevel)

__Default Indigo Values__:

* Active: **onState** (all)
* CurrentHumidifierDehumidifierState: **TBD**
* TargetHumidifierDehumidifierState: **TBD**
* CurrentRelativeHumidity: **sensorValue** (all) | **relativeHumidity** (Device.com.fogbert.indigoplugin.wunderground.wunderground) | **humidityInput1** (ThermostatDevice)
* LockPhysicalControls: **TBD**
* Name: **TBD**
* RotationSpeed: **speedLevel** (SpeedControlDevice) | **brightness** (DimmerDevice)
* RelativeHumidityHumidifierThreshold: **TBD**
* SwingMode: **TBD**
* RelativeHumidityDehumidifierThreshold: **TBD**
* WaterLevel: **TBD**


***
### HumiditySensor

**Device**: Humidity Sensor

**Required**: [CurrentRelativeHumidity](#currentrelativehumidity)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* CurrentRelativeHumidity: **humidityInput1** (ThermostatDevice) | **sensorValue** (all) | **relativeHumidity** (all) | **humidity** (all) | **Humidity** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon) | **d01_humidity** (Device.com.fogbert.indigoplugin.fantasticwWeather.Daily)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### IrrigationSystem

**Device**: Irrigation System

**Notes**: This service will automatically refresh back to HomeKit every 5 seconds if it is connected to an Indigo irrigation controller and if the controller has an active zone running so it can inform HomeKit of the number of remaining seconds left on the __current zone__.

**Required**: [Active](#active) | [ProgramMode](#programmode) | [InUse](#inuse)

**Optional**: [StatusFault](#statusfault) | [RemainingDuration](#remainingduration) | [Name](#name)

__Default Indigo Values__:

* Active: **onState** (all) | **activeZone** (SprinklerDevice)
* ProgramMode: **Calculated** (sprinklerProgramMode)
* InUse: **onState** (all) | **activeZone** (SprinklerDevice)
* StatusFault: **TBD**
* RemainingDuration: **Calculated** (sprinklerRemainingDuration)
* Name: **TBD**


***
### LeakSensor

**Device**: Leak Sensor

**Required**: [LeakDetected](#leakdetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* LeakDetected: **onState** (all) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### LightSensor

**Device**: Light Sensor

**Required**: [CurrentAmbientLightLevel](#currentambientlightlevel)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* CurrentAmbientLightLevel: **sensorValue** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Lightbulb

**Device**: Lightbulb

**Required**: [On](#on)

**Optional**: [Hue](#hue) | [Saturation](#saturation) | [ColorTemperature](#colortemperature) | [Name](#name) | [Brightness](#brightness)

__Default Indigo Values__:

* On: **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **status.connected** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker) | **binaryOutput1** (MultiIODevice) | **onState** (all) | **Calculated** (SenseMeLightToggle) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* Hue: **Calculated** (HSV)
* Saturation: **Calculated** (HSV)
* ColorTemperature: **Calculated** (HSV)
* Name: **TBD**
* Brightness: **speedLevel** (SpeedControlDevice) | **Calculated** (SenseMeLightLevel) | **volume** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker) | **brightness** (DimmerDevice)


***
### LockMechanism

**Device**: Lock Mechanism

**Required**: [LockTargetState](#locktargetstate) | [LockCurrentState](#lockcurrentstate)

**Optional**: [Name](#name)

__Default Indigo Values__:

* LockTargetState: **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* LockCurrentState: **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice)
* Name: **TBD**


***
### Microphone

**Device**: Microphone (3rd Party and Siri Only)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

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

* MotionDetected: **motion** (Device.org.cynic.securityspy.camera) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### OccupancySensor

**Device**: Occupancy Sensor

**Required**: [OccupancyDetected](#occupancydetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* OccupancyDetected: **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **Calculated** (piBeaconStatus) | **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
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
### PlaybackDeviceService

**Device**: Playback Device Service (3rd Party Only)

**Required**: [PlaybackState](#playbackstate)

**Optional**: [MediaItemAlbumName](#mediaitemalbumname) | [MediaItemArtist](#mediaitemartist) | [MediaItemName](#mediaitemname)

__Default Indigo Values__:

* PlaybackState: **Calculated** (itunesPlaybackState)
* MediaItemAlbumName: **album** (Device.com.perceptiveautomation.indigoplugin.itunes.mediaserver)
* MediaItemArtist: **artist** (Device.com.perceptiveautomation.indigoplugin.itunes.mediaserver)
* MediaItemName: **track** (Device.com.perceptiveautomation.indigoplugin.itunes.mediaserver)


***
### SecuritySystem

**Device**: Security System

**Required**: [SecuritySystemTargetState](#securitysystemtargetstate) | [SecuritySystemCurrentState](#securitysystemcurrentstate)

**Optional**: [StatusTampered](#statustampered) | [StatusFault](#statusfault) | [SecuritySystemAlarmType](#securitysystemalarmtype) | [Name](#name)

__Default Indigo Values__:

* SecuritySystemTargetState: **onState** (all) | **Calculated** (dscKeypadState)
* SecuritySystemCurrentState: **onState** (all) | **Calculated** (dscKeypadState)
* StatusTampered: **TBD**
* StatusFault: **TBD**
* SecuritySystemAlarmType: **TBD**
* Name: **TBD**


***
### Slat

**Device**: Slat (3rd Party and Siri Only)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [CurrentSlatState](#currentslatstate) | [SlatType](#slattype)

**Optional**: [TargetTiltAngle](#targettiltangle) | [Name](#name) | [SwingMode](#swingmode) | [CurrentTiltAngle](#currenttiltangle)

__Default Indigo Values__:

* CurrentSlatState: **onState** (all)
* SlatType: **TBD**
* TargetTiltAngle: **TBD**
* Name: **TBD**
* SwingMode: **TBD**
* CurrentTiltAngle: **TBD**


***
### SmokeSensor

**Device**: Smoke Sensor

**Required**: [SmokeDetected](#smokedetected)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* SmokeDetected: **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **onState** (all) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Speaker

**Device**: Speaker (3rd Party, Mute control in Home, Full Siri)

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [Mute](#mute)

**Optional**: [Volume](#volume) | [Name](#name)

__Default Indigo Values__:

* Mute: **onState** (all) | **status.disconnected** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Volume: **brightness** (all) | **volume** (Device.com.perceptiveautomation.indigoplugin.airfoilpro.speaker)
* Name: **TBD**


***
### StatelessProgrammableSwitch

**Device**: Stateless Programmable Switch

**Required**: [ProgrammableSwitchEvent](#programmableswitchevent)

**Optional**: None

__Default Indigo Values__:

* ProgrammableSwitchEvent: **TBD**


***
### Switch

**Device**: Switch

**Required**: [On](#on)

**Optional**: None

__Default Indigo Values__:

* On: **recording** (Device.org.cynic.securityspy.camera) | **onState** (all) | **activeZone** (SprinklerDevice) | **fanIsOn** (ThermostatDevice) | **binaryOutput1** (MultiIODevice) | **state.open** (Device.com.frightideas.indigoplugin.dscAlarm.alarmZone) | **convertedBoolean** (Device.com.eps.indigoplugin.device-extensions.epsdecon)


***
### TemperatureSensor

**Device**: Temperature Sensor

**Required**: [CurrentTemperature](#currenttemperature)

**Optional**: [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusTampered](#statustampered) | [Name](#name) | [StatusLowBattery](#statuslowbattery)

__Default Indigo Values__:

* CurrentTemperature: **sensorValue** (SensorDevice) | **temp** (all) | **Temperature** (all) | **convertedValue** (Device.com.eps.indigoplugin.device-extensions.epsdecon) | **temperatureInput1** (ThermostatDevice) | **temperature** (all) | **d01_temperatureHigh** (Device.com.fogbert.indigoplugin.fantasticwWeather.Daily) | **temperature_F** (Device.com.perceptiveautomation.indigoplugin.weathersnoop.ws3station)
* StatusActive: **TBD**
* StatusFault: **TBD**
* StatusTampered: **TBD**
* Name: **TBD**
* StatusLowBattery: **Calculated** (lowbattery)


***
### Thermostat

**Device**: Thermostat

**Required**: [CurrentHeatingCoolingState](#currentheatingcoolingstate) | [TargetTemperature](#targettemperature) | [TemperatureDisplayUnits](#temperaturedisplayunits) | [CurrentTemperature](#currenttemperature) | [TargetHeatingCoolingState](#targetheatingcoolingstate)

**Optional**: [HeatingThresholdTemperature](#heatingthresholdtemperature) | [TargetRelativeHumidity](#targetrelativehumidity) | [CoolingThresholdTemperature](#coolingthresholdtemperature) | [Name](#name) | [CurrentRelativeHumidity](#currentrelativehumidity)

__Default Indigo Values__:

* CurrentHeatingCoolingState: **Calculated** (nestHvacMode) | **Calculated** (thermHVACMode)
* TargetTemperature: **Calculated** (thermTemperatureSetPoint)
* TemperatureDisplayUnits: **Calculated** (serverCorFSetting)
* CurrentTemperature: **temperatureInput1** (ThermostatDevice)
* TargetHeatingCoolingState: **Calculated** (thermHVACModeSet)
* HeatingThresholdTemperature: **heatSetpoint** (ThermostatDevice)
* TargetRelativeHumidity: **TBD**
* CoolingThresholdTemperature: **coolSetpoint** (ThermostatDevice)
* Name: **TBD**
* CurrentRelativeHumidity: **humidityInput1** (ThermostatDevice)


***
### Valve

**Device**: Valve

**Notes**: This service is unsupported by the native Apple Home application but is supported, in varying degrees, in 3rd party HomeKit apps.  Apps tested with this service that work are the [non-Apple version of Home](https://itunes.apple.com/us/app/home-smart-home-automation/id995994352?mt=8) and [Elgato Eve](https://itunes.apple.com/us/app/elgato-eve/id917695792?mt=8).

**Required**: [Active](#active) | [ValveType](#valvetype) | [InUse](#inuse)

**Optional**: [StatusFault](#statusfault) | [Name](#name) | [ServiceLabelIndex](#servicelabelindex) | [IsConfigured](#isconfigured) | [SetDuration](#setduration) | [RemainingDuration](#remainingduration)

__Default Indigo Values__:

* Active: **onState** (all)
* ValveType: **TBD**
* InUse: **onState** (all)
* StatusFault: **TBD**
* Name: **TBD**
* ServiceLabelIndex: **TBD**
* IsConfigured: **TBD**
* SetDuration: **TBD**
* RemainingDuration: **TBD**


***
### Window

**Device**: Window

**Required**: [CurrentPosition](#currentposition) | [TargetPosition](#targetposition) | [PositionState](#positionstate)

**Optional**: [HoldPosition](#holdposition) | [ObstructionDetected](#obstructiondetected) | [Name](#name)

__Default Indigo Values__:

* CurrentPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* TargetPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* PositionState: **TBD**
* HoldPosition: **TBD**
* ObstructionDetected: **TBD**
* Name: **TBD**


***
### WindowCovering

**Device**: Window Covering

**Required**: [CurrentPosition](#currentposition) | [TargetPosition](#targetposition) | [PositionState](#positionstate)

**Optional**: [CurrentHorizontalTiltAngle](#currenthorizontaltiltangle) | [CurrentVerticalTiltAngle](#currentverticaltiltangle) | [ObstructionDetected](#obstructiondetected) | [TargetHorizontalTiltAngle](#targethorizontaltiltangle) | [HoldPosition](#holdposition) | [TargetVerticalTiltAngle](#targetverticaltiltangle) | [Name](#name)

__Default Indigo Values__:

* CurrentPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* TargetPosition: **brightness** (all) | **Calculated** (onStateToFullBrightness)
* PositionState: **TBD**
* CurrentHorizontalTiltAngle: **TBD**
* CurrentVerticalTiltAngle: **TBD**
* ObstructionDetected: **TBD**
* TargetHorizontalTiltAngle: **TBD**
* HoldPosition: **TBD**
* TargetVerticalTiltAngle: **TBD**
* Name: **TBD**


***


## Characteristics

**Index**: [Active](#active) | [BatteryLevel](#batterylevel) | [Brightness](#brightness) | [CarbonDioxideDetected](#carbondioxidedetected) | [CarbonDioxideLevel](#carbondioxidelevel) | [CarbonDioxidePeakLevel](#carbondioxidepeaklevel) | [CarbonMonoxideDetected](#carbonmonoxidedetected) | [CarbonMonoxideLevel](#carbonmonoxidelevel) | [CarbonMonoxidePeakLevel](#carbonmonoxidepeaklevel) | [ChargingState](#chargingstate) | [ColorTemperature](#colortemperature) | [ContactSensorState](#contactsensorstate) | [CoolingThresholdTemperature](#coolingthresholdtemperature) | [CurrentAirPurifierState](#currentairpurifierstate) | [CurrentAmbientLightLevel](#currentambientlightlevel) | [CurrentDoorState](#currentdoorstate) | [CurrentFanState](#currentfanstate) | [CurrentHeaterCoolerState](#currentheatercoolerstate) | [CurrentHeatingCoolingState](#currentheatingcoolingstate) | [CurrentHorizontalTiltAngle](#currenthorizontaltiltangle) | [CurrentHumidifierDehumidifierState](#currenthumidifierdehumidifierstate) | [CurrentPosition](#currentposition) | [CurrentRelativeHumidity](#currentrelativehumidity) | [CurrentSlatState](#currentslatstate) | [CurrentTemperature](#currenttemperature) | [CurrentVerticalTiltAngle](#currentverticaltiltangle) | [FilterChangeIndication](#filterchangeindication) | [FilterLifeLevel](#filterlifelevel) | [HeatingThresholdTemperature](#heatingthresholdtemperature) | [HoldPosition](#holdposition) | [Hue](#hue) | [InUse](#inuse) | [IsConfigured](#isconfigured) | [LeakDetected](#leakdetected) | [LockCurrentState](#lockcurrentstate) | [LockPhysicalControls](#lockphysicalcontrols) | [LockTargetState](#locktargetstate) | [MediaItemAlbumName](#mediaitemalbumname) | [MediaItemArtist](#mediaitemartist) | [MediaItemName](#mediaitemname) | [MotionDetected](#motiondetected) | [Mute](#mute) | [Name](#name) | [NitrogenDioxideDensity](#nitrogendioxidedensity) | [ObstructionDetected](#obstructiondetected) | [OccupancyDetected](#occupancydetected) | [On](#on) | [OutletInUse](#outletinuse) | [OzoneDensity](#ozonedensity) | [PM10Density](#pm10density) | [PM2_5Density](#pm2_5density) | [PlaybackState](#playbackstate) | [PositionState](#positionstate) | [ProgramMode](#programmode) | [ProgrammableSwitchEvent](#programmableswitchevent) | [RelativeHumidityDehumidifierThreshold](#relativehumiditydehumidifierthreshold) | [RelativeHumidityHumidifierThreshold](#relativehumidityhumidifierthreshold) | [RemainingDuration](#remainingduration) | [ResetFilterIndication](#resetfilterindication) | [RotationDirection](#rotationdirection) | [RotationSpeed](#rotationspeed) | [Saturation](#saturation) | [SecuritySystemAlarmType](#securitysystemalarmtype) | [SecuritySystemCurrentState](#securitysystemcurrentstate) | [SecuritySystemTargetState](#securitysystemtargetstate) | [SelectedRTPStreamConfiguration](#selectedrtpstreamconfiguration) | [ServiceLabelIndex](#servicelabelindex) | [SetDuration](#setduration) | [SetupEndpoints](#setupendpoints) | [SlatType](#slattype) | [SmokeDetected](#smokedetected) | [StatusActive](#statusactive) | [StatusFault](#statusfault) | [StatusLowBattery](#statuslowbattery) | [StatusTampered](#statustampered) | [StreamingStatus](#streamingstatus) | [SulphurDioxideDensity](#sulphurdioxidedensity) | [SupportedAudioStreamConfiguration](#supportedaudiostreamconfiguration) | [SupportedRTPConfiguration](#supportedrtpconfiguration) | [SupportedVideoStreamConfiguration](#supportedvideostreamconfiguration) | [SwingMode](#swingmode) | [TargetAirPurifierState](#targetairpurifierstate) | [TargetDoorState](#targetdoorstate) | [TargetFanState](#targetfanstate) | [TargetHeaterCoolerState](#targetheatercoolerstate) | [TargetHeatingCoolingState](#targetheatingcoolingstate) | [TargetHorizontalTiltAngle](#targethorizontaltiltangle) | [TargetHumidifierDehumidifierState](#targethumidifierdehumidifierstate) | [TargetPosition](#targetposition) | [TargetRelativeHumidity](#targetrelativehumidity) | [TargetTemperature](#targettemperature) | [TargetTiltAngle](#targettiltangle) | [TargetVerticalTiltAngle](#targetverticaltiltangle) | [TemperatureDisplayUnits](#temperaturedisplayunits) | [VOCDensity](#vocdensity) | [ValveType](#valvetype) | [Volume](#volume) | [WaterLevel](#waterlevel)

***

### Active

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([active, inactive])
	readonly = False
	notify = True


***
### BatteryLevel

	value = 0
	maxValue = 100
	minValue = 0
	readonly = True
	notify = True


***
### Brightness

	value = 0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### CarbonDioxideDetected

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([levels normal, levels abnormal])
	readonly = True
	notify = True


***
### CarbonDioxideLevel

	value = 0.0
	maxValue = 10000
	minValue = 0
	readonly = False
	notify = True


***
### CarbonDioxidePeakLevel

	value = 0.0
	maxValue = 10000
	minValue = 0
	readonly = False
	notify = True


***
### CarbonMonoxideDetected

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([levels normal, levels abnormal])
	readonly = True
	notify = True


***
### CarbonMonoxideLevel

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### CarbonMonoxidePeakLevel

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### ChargingState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([not charging, charging, not chargable])
	readonly = False
	notify = True


***
### ColorTemperature

	value = 140
	maxValue = 15000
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
	maxValue = 38
	minValue = 10
	readonly = False
	notify = True


***
### CurrentAirPurifierState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([inactive, idle, purifying air])
	readonly = True
	notify = True


***
### CurrentAmbientLightLevel

	value = 0.0
	maxValue = 100
	minValue = 0.0001
	readonly = True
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
### CurrentHeaterCoolerState

	value = 1
	maxValue = 3
	minValue = 0
	validValues = [0, 1, 2, 3] ([inactive, idle, heating, cooling])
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
### CurrentHorizontalTiltAngle

	value = 0
	maxValue = 90
	minValue = -90
	readonly = True
	notify = True


***
### CurrentHumidifierDehumidifierState

	value = 0
	maxValue = 3
	minValue = 0
	validValues = [0, 1, 2, 3] ([inactive, idle, humidifying, dehumidifying])
	readonly = True
	notify = True


***
### CurrentPosition

	value = 0
	maxValue = 100
	minValue = 0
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
### CurrentSlatState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([fixed, jammed, swinging])
	readonly = False
	notify = True


***
### CurrentTemperature

	value = 0.0
	maxValue = 500
	minValue = -100
	readonly = True
	notify = True


***
### CurrentVerticalTiltAngle

	value = 0
	maxValue = 90
	minValue = -90
	readonly = True
	notify = True


***
### FilterChangeIndication

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([filter OK, change filter])
	readonly = False
	notify = True


***
### FilterLifeLevel

	value = 0.0
	maxValue = 100
	minValue = 0
	readonly = True
	notify = True


***
### HeatingThresholdTemperature

	value = 0.0
	maxValue = 38
	minValue = 0
	readonly = False
	notify = True


***
### HoldPosition

	value = True
	validValues = [True, False]
	readonly = True
	notify = False


***
### Hue

	value = 0.0
	maxValue = 360.0
	minValue = 0.0
	readonly = False
	notify = True


***
### InUse

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([not in use, in use])
	readonly = True
	notify = True


***
### IsConfigured

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([not configured, is configured])
	readonly = False
	notify = True


***
### LeakDetected

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([leak not detected, leak detected])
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
### MediaItemAlbumName

	value = 
	readonly = True
	notify = True


***
### MediaItemArtist

	value = 
	readonly = True
	notify = True


***
### MediaItemName

	value = 
	readonly = True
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
### NitrogenDioxideDensity

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### ObstructionDetected

	value = False
	validValues = [True, False]
	readonly = True
	notify = False


***
### OccupancyDetected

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
### OzoneDensity

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### PM10Density

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### PM2_5Density

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### PlaybackState

	value = 2
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([playing, paused, stopped])
	readonly = False
	notify = True


***
### PositionState

	value = 2
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([decreasing, increasing, stopped])
	readonly = True
	notify = True


***
### ProgramMode

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([no program scheduled, program scheduled, manual mode])
	readonly = True
	notify = True


***
### ProgrammableSwitchEvent

	value = 2
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([single press, double press, long press])
	readonly = True
	notify = True


***
### RelativeHumidityDehumidifierThreshold

	value = 0.0
	maxValue = 100.0
	minValue = 0.0
	readonly = False
	notify = True


***
### RelativeHumidityHumidifierThreshold

	value = 0.0
	maxValue = 100.0
	minValue = 0.0
	readonly = False
	notify = True


***
### RemainingDuration

	value = 0
	maxValue = 43200
	minValue = 0
	readonly = True
	notify = True


***
### ResetFilterIndication

	value = 1
	maxValue = 1
	minValue = 1
	validValues = [1] ([reset filter indication])
	readonly = False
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
	maxValue = 100.0
	minValue = 0.0
	readonly = False
	notify = True


***
### SecuritySystemAlarmType

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([no alarm, alarm])
	readonly = True
	notify = True


***
### SecuritySystemCurrentState

	value = 0
	maxValue = 4
	minValue = 0
	validValues = [0, 1, 2, 3, 4] ([stay armed, away armed, night armed, disarmed, alarm triggered])
	readonly = True
	notify = True


***
### SecuritySystemTargetState

	value = 0
	maxValue = 4
	minValue = 0
	validValues = [0, 1, 2, 3] ([stay arm, away arm, night arm, disarm])
	readonly = False
	notify = True


***
### SelectedRTPStreamConfiguration

	value = 
	readonly = True
	notify = False


***
### ServiceLabelIndex

	value = 1
	maxValue = 255
	minValue = 1
	readonly = False
	notify = False


***
### SetDuration

	value = 0
	maxValue = 43200
	minValue = 0
	readonly = False
	notify = True


***
### SetupEndpoints

	value = 
	readonly = True
	notify = True


***
### SlatType

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([horizontal, vertical])
	readonly = True
	notify = True


***
### SmokeDetected

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([smoke not detected, smoke detected])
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
### StreamingStatus

	value = 
	readonly = True
	notify = True


***
### SulphurDioxideDensity

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### SupportedAudioStreamConfiguration

	value = 
	readonly = True
	notify = False


***
### SupportedRTPConfiguration

	value = 
	readonly = True
	notify = False


***
### SupportedVideoStreamConfiguration

	value = 
	readonly = True
	notify = False


***
### SwingMode

	value = 0
	maxValue = 1
	minValue = 0
	validValues = [0, 1] ([disabled, enabled])
	readonly = False
	notify = True


***
### TargetAirPurifierState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1] ([manual, auto])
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
### TargetHeaterCoolerState

	value = 1
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([auto, heat, cool])
	readonly = True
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
### TargetHorizontalTiltAngle

	value = 0
	maxValue = 90
	minValue = -90
	readonly = False
	notify = True


***
### TargetHumidifierDehumidifierState

	value = 0
	maxValue = 2
	minValue = 0
	validValues = [0, 1, 2] ([humidifier or dehumidifier, humidifier, dehumidifier])
	readonly = False
	notify = True


***
### TargetPosition

	value = 0
	maxValue = 100
	minValue = 0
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
	maxValue = 38
	minValue = 10
	readonly = False
	notify = True


***
### TargetTiltAngle

	value = 0
	maxValue = 90
	minValue = -90
	readonly = False
	notify = True


***
### TargetVerticalTiltAngle

	value = 0
	maxValue = 90
	minValue = -90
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
### VOCDensity

	value = 0.0
	maxValue = 1000.0
	minValue = 0.0
	readonly = True
	notify = True


***
### ValveType

	value = 0
	maxValue = 3
	minValue = 0
	validValues = [0, 1, 2, 3] ([generic, irrigation, shower head, water faucet])
	readonly = True
	notify = True


***
### Volume

	value = 0
	maxValue = 100
	minValue = 0
	readonly = False
	notify = True


***
### WaterLevel

	value = 0.0
	maxValue = 100.0
	minValue = 0.0
	readonly = True
	notify = True
