LEDs can be turned on and off at will. They are used to give feedback to the users by shining a light of certain color, or not.

For a simple example using LEDs look at the [[Blink application description|Apps::Blink]] - [or at: MansOS/apps/demo/Blink](../tree/master/apps/demo/Blink)

## Location

LED names and aliases are defined in the respective platform's directory, in ledslist.h file.

However, the functions they support are created in [MansOS/mos/include/leds.h](../tree/master/mos/include/leds.h)

## Functions
### Individual LEDs
For example, the `redLed` has the following functions available:

    void redLedInit(void)
    void redLedSet(uint8_t val)
    void redLedOn(void)
    void redLedOff(void)
    void redLedToggle(void)
    uint_t redLedGet(void)
    uint_t redLedMask(void)

Every LED also has the following constants (enums) associated with it:

    redLed_num  // the number in the order of LEDs
    redLed_mask // the mask when addressing this LED in the all-LED configuration bitmask

### Multiple LEDs

* Initialize the LED pins, turn them off 

        void initLeds()

* Set LEDs from a bitmask

        void ledsSet(uint_t led_bitmask)

* Which LEDs are on? Returns a bitmask with the status of all LEDs

        uint_t ledsGet(void)

* Turn LEDs on using a bitmask

        ledsOn(led_bitmask)

* Turn LEDs off using a bitmask

        ledsOff(led_bitmask)

* Toggle LEDs using a bitmask

        ledsToggle(led_bitmask)
