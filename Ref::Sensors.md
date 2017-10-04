Typical sensors present on telosb platform: total solar radiation, photosynthetic radiation, humidity, temperature.

# Functions

* Read a total solar radiation
```C
uint16_t totalSolarRadiationRead()
```
* Read a total photosynthetic radiation
```C
uint16_t photosyntheticRadiationRead()
```
* Read humidity
```C
uint16_t humidityRead()
```
* Read temperature
```C
uint16_t temperatureRead()
```

# Configuration

In order to use sensors the following lines must be added to config file:

* For solar and photosynthetic radiation
```C
USE_ADC=y
```
* For humidity and temperature
```C
USE_HUMIDITY=y
```