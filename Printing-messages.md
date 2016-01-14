In MansOS you can easily print text messages to serial port. Actually, you could print to radio as well. This makes debugging much easier. An example of this is in the PrintADC demo application, available here:
[MasnOS/apps/demo/PrintADC](../tree/main/apps/demo/PrintADC)

This is how you do it:
1. include `stdmansos.h`
2. use `PRINTF(...)` wherever you need to print. The syntax is similar to the popular printf() function, including the codes for the parameter types and escape codes.

## Example

#include "stdmansos.h"

In the following example we read ADC value and print it using `PRINTF()` to the serial port. The default data transmission (Baud) rate is determined by the platform. We also print a plain text - a newline.

    void appMain(void)
    {
        uint16_t channel = 0;
        uint16_t val;

        adcInit();

        for (;;) {                   // Loop forever
            val = adcRead(channel);  // Read ADC value

            PRINTF("\t%i", val);     // Print value
            PRINTF("\n");            // Print text (a newline)

            mdelay(1000);            // Wait 1 second
        }
    }

