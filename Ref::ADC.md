Analog to Digital Converter (ADC) allows reading an analog, for example, sensor signal or battery voltage and converting it to a digital form.

# Location

* [mos/include/adc.h](../tree/master/mos/include/adc.h)

# Functions
* Turn ADC on
```C
void adcOn(void)
```
* Turn ADC off
```C
void adcOff(void)
```
* Read a specific ADC channel
```C
uint16_t adcRead(uint8_t channel)
```
* Set a specifc ADC channel as the currently active
```C
void adcSetChannel(uint8_t channel)
```
* Read the currently active ADC channel (must be selected with adcSetChannel()!)
```C
uint16_t adcReadFast(void)
```
* Get the number of total ADC channels
```C
uint_t adcGetChannelCount(void)
```
* Init the ADC (done by the kernel)
```C
void adcInit(void)
```

# Example
An example is the PrintADC demo application:
[MasnOS/apps/demo/PrintADC](../tree/master/apps/demo/PrintADC)
