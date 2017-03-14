## Design Requirements
Requirements design phase for Amaranth i2 is closed, here below you find the reference configuration.

[Software Definition](https://github.com/BasicAirData/AirDataComputer/wiki/Software)

[Now is time to set objectives for the future releases!](https://github.com/BasicAirData/AirDataComputer/wiki/Requirements,-Work-in-Progress)

## Reference Configuration

Since it is possible to change some characteristic of the unit selecting different hardware, we propose a reference configuration. The reference configuration will have the following characteristics.

Overall weight: 48 grams

Overall dimensions: Without push in fittings, 58×40.5×70.1 mm. With FESTO push in fittings, 58×40.5×85.3 mm

Assembly time: About 3 hours

Overall cost: 170 Eur (February 2016)

Power and Supply Current: Power to the ADC is supplied through a standard micro USB port, the same port is used to transfer data. Without Bluetooth module 15 mA. With Bluetooth module in standby  40 mA. With Bluetooth module in RX mode, typical 50 mA and max 75 mA. With Bluetooth module in TX mode, max current case 115 mA and typical current case 80 mA. The maximum drain case is about 0.4 W, 1440 J in one hour. A medium/small power bank rated 2200 mAh should be able, at rough, to provide 39600J. 39600/1440=27.5 hours of battery time in the worst, never likely to happen, case. Let’s pretend the TX is on all the time at 80 mA, with the same power bank our autonomy will be 41.6 hours. Let’s pretend now that our device is, most realistically but still severe use case, either in TX mode or in RX mode; the average current drain will be 65 mA. The estimated endurance will be now 51.3 hours. Without the Bluetooth module, our autonomy will be 222.2 hours.

Ratings: Maximum measurable IAS @ standard conditions and 2sigma.(106.13 +- 0.53)m/s 382.06 km/h.(33.56 +- 1.67)m/s 120.82 km/h. Raw sensor Range (-1,+1) Psi. Sample speed 50 Hz (user selectable). 

Altitude, ISA (<4000, infinity) MSL.Raw sensor Range (0, 160000)Pa. Sample speed 50 Hz (user selectable). Uncertainty 2sigma,  0.056m @ 50 MSL and 0.064 m @ 1000 MSL. 

Bluetooth: Present

Micro SD Card Reader: Present + SD Card 4GB

Temperature measurement: Not present but advisable in many applications. May require an OAT probe. Implementable with semiconductor based thermometers, that code and hardware work on the ADC, attention this is a low-frequency solution.

