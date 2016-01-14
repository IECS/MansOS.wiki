GPIO controls general purpose pins, for setting their levels low and high, as well as for reading their level values.

# Location

mos/arch/pc/gpio_hal.h
mos/arch/msp430/gpio_hal.h
mos/arch/avr/gpio_hal.h

# Functions

Note, that port and pin may be symbolic values for certain platforms.

```C
pinAsInput( port, pin )
pinAsOutput( port, pin )
int pinRead( port, pin )
void pinWrite( port, pin )
```

# Example

```C
#include "gpio_hal.h"

int val;

// Initialize pins
pinAsInput( 1, 2 );    // Declare Port 1 pin 2 as input
pinAsOutput( 3, 4 );   // Declare Port 1 pin 2 as output

// Use pins
val = pinRead( 1, 2);  // Read the pin value
pinWrite( 3, 4, val);  // Write a value to the pin
```