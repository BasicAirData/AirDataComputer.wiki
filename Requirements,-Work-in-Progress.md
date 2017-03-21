## Requirements for the next release of ADC, work in progress
[Mailing list is the best way to interact](http://vps139588.ovh.net/cgi-bin/mailman/listinfo/basicairdata).
Design Requirements lead the development of a project, we are open to new suggestions and new feature requirements. We will post our team requirements as we proceed. Comments are welcome.

## Goal of Air Data Computer design

The design should be DIY oriented and the unit should be reconfigurable to be able to cope with multiple basic applications. We should decrease further the work needed to build a unit. The requirements will be grouped here below ordered by application type. Check this list of [basic applications](https://github.com/BasicAirData/AirDataComputer/blob/master/Software/applications.md).

## General layout

The ADC will be connected with two pneumatic connections to a Pitot-Static probe. Outside temperature sensor will be wired to the ADC with an extension cable. Power is supplied by a battery or by a USB cable. Communication is provided via USB link or by a Bluetooth connection. All the sensor data computation will be carried out within the onboard MCU. The unit can save data on an SD board.

### RC/Miniature aircraft/Telemetry/Airborne/Bicycle

#### 1. True air speed measurement

##### Special requirements

* Sensors should be pluggable. That will be useful for sensor calibration and replacement. Sensors substitution allow to handle custom airspeed ranges or to achieve better accuracy.
* Mounting tabs compatible with RC servo mounts.
* Usable Pitot-Static probe should be Basic Air Data type or third party
* Printed Circuit board design open and free
* Enclosure 3D model open and free

##### Measurements required

* Airspeed, the reference range is 40 to 200 km/h (10.5 to 55 m/s).
Required accuracy is better than 0.5 m/s at 10.5 m/s.
* To calculate the true air speed the measurement of outside temperature and static pressure are necessary. The static pressure will be used also to calculate the barometric altitude. Barometric altitude error should be 0.5 m at sea level.
* Necessary sensors: 1x Differential pressure sensor (102 Pa to 1850 Pa) - 1x Absolute pressure  sensor (110000 Pa to 63000 Pa, to accommodate -800 MSL to 4000 MSL) - 1x External temperature sensor (-25°C to 60°C). Accuracy 0.5 degree Kelvin (is that [one](http://www.watterott.com/media/files_public/nrftibihkd/TMP35_36_37.pdf) ok?)
* Sensors sample rate 50Hz

##### Weight 

Under 40 grams.

##### Dimensions

It is better a slender shape, mainly to fit into fuselages. A bounding box of about 60x35x20 mm is fine.

##### On board memory and log

SD card on board

##### Interface requirements

* The unit should be fully capable of operating in stand-alone mode. Configuration and data download is possible via a wireless link.
* The unit should be connectable to Android-based devices.
* The unit data should be integrated seamlessly with GPS Logger app data.

##### Pneumatic connection

Push-in fittings or simple nipple connection. User selectable.

##### Power

* Battery powered or powered through USB.
* Current drain in worst case scenario about 80 mA.

##### Over all cost

100 Eur

#### 2. Bicycle Logger

##### Measurements required 

Airspeed range 10 to 80 km /h.

## Heating, Ventilation, & Air Conditioning

##### Measurements required 

Airspeed within piping. Range 0.5 to 4 m/s.

For flow rate calculation a temperature measurement in required.
