Welcome to the CyrCraft LED development wiki!  This is my first GitHub project, so I'll apologize in advance if it's not organized very well!

To simplify nomenclature, I'll refer to the project in full as CyrLED.  CyrLED is currently based on the [Teensy 3.1/3.2](https://www.pjrc.com/teensy/teensy31.html) microcontroller.  This is a fast, compact, Arduino compatible development board with a well established community behind it.

### CyrLED Development Kit
To get started you'll need at minimum, a [Teensy](https://www.pjrc.com/teensy/teensy31.html) 3.1 or 3.2 development board, a strip of [WS2812b LEDs](http://www.amazon.com/NooElec-Addressable-Waterproof-Connectors-Pre-Soldered/dp/B00JR0MJIU/ref=sr_1_2?ie=UTF8&qid=1446153945&sr=8-2&keywords=ws2812b), a micro USB cable, and a computer capable of running the [Arduino IDE](https://www.arduino.cc/en/Main/Software) and the [TeensyDuino plugin](https://www.pjrc.com/teensy/teensyduino.html) for Arduino.  A standard development kit will also be available on the [CyrCraft website](http://cyrcraft.com).

If you already have a CyrCraft LED Cyr wheel, you won't need to buy a CyrLED development kit, as all the necessary hardware is already inside the wheel.  But having extras might still be helpful for prototyping without pulling the Teensy out of the wheel or needing the entire wheel nearby to see what a pattern will look like.

Additional hardware to be incorporated may include an Xbee wireless module, an accelerometer/gyro, an SD card reader, a bluetooth LE module, or various switches.  At this point, there is no documentation on how to include these, but I hope to see it come together over the next few months.

### Libraries:
There are a ton of LED libraries that will work with this hardware.  But I really like the [FastLED](https://github.com/FastLED/FastLED/wiki/Overview) library by [Daniel Garcia](https://github.com/focalintent)
