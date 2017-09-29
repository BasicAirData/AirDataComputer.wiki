## Description
A suite of software is needed to handle with comfort all the required functionalities. It's possible to find three well define categories

* [Firmware](https://github.com/BasicAirData/AirDataComputer/wiki/Firmware)
* Android 
* Online DB

The [Firmware](https://en.wikipedia.org/wiki/Firmware) is the code that should run on every ADC. That includes all the basic operating and test functions. In our case, the firmware is built for a Teensy 3.5/3.6 microcontroller. The development IDE is the same used by Arduino.

Android software category includes everything needed to manage the ADC [from an Android Bluetooth-enabled device](https://www.youtube.com/watch?v=QlHsClW4r4Q). A [Bluetooth Helper library](https://github.com/BasicAirData/BluetoothHelper) has been developed on purpose.

Online DB indicates the possibility to use a database over the internet for the Android support applications.

### Built test & Unit testing
Continue integration [with Travis service](https://travis-ci.org/BasicAirData/AirDataComputer/builds)
The [unit testing](https://en.wikipedia.org/wiki/Unit_testing) is now "hand made" on local PC. New test cases and suggestions are welcome, integration with Travis will follow (see [issue #43](https://github.com/BasicAirData/AirDataComputer/issues/43))