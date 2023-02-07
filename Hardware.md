The hardware of this station is quite varied.

# Microcontroller
I chose to use a Raspberry Pi Pico W as the microcontroller unit outside. It's extremely cheap, has community made Arduino compatibility layers, and isn't hard to find unlike the actual SBCs.
https://www.pishop.ca/product/raspberry-pi-pico-w/

# Sensors
Most sensors I bought from Adafruit, but you could probably get away with sourcing them from Sparkfun or wherever works for you. All sensors are optional, and the code will dynamically adapt to what sensors are available. I chose to add as many as I could (and the cost is still below commercial units!)

* Temperature/%RH: SHT4x (I used a SHT40 since SHT45 wasn't in stock at the time): https://www.adafruit.com/product/4885
* Pressure: MPL3115A2: https://www.adafruit.com/product/1893
* Light level: TSL2591: https://www.adafruit.com/product/1980
* UV light: GUVA-S12SD: https://www.adafruit.com/product/1918
* Air quality: ENS160: https://www.adafruit.com/product/5606
* Magnetometer: LIS2MDL: https://www.adafruit.com/product/4488
* Wind speed/direction + rain sensor: https://www.sparkfun.com/products/15901 (I bought this from a Canadian source to save on shipping costs: https://www.pishop.ca/product/weather-meter-kit/)

# Enclosure
I bought a simple Stevenson Screen off Amazon to save some time, and because no matter what it was still cheaper than DIYing one. https://www.amazon.ca/dp/B01M64ISDE?psc=1

Alongside that, I bought some cheap nylon mesh to keep wasps out, since I thought that was going to perhaps be an issue. However, after receiving it, I realized it's much smaller than it looks. I still put the mesh on the inside, just to be safe, but you may not want to. Originally, I was going to also drill a hole in the top of this to place the light sensor through, but it also just happens that the only cheap weatherproof case I could buy had a clear lid. Assuming UV passes through it (I haven't tested it yet!) the light sensors will go in there to save me the pain of waterproofing them.

Speaking of the weatherproof case, I also bought this from Adafruit!
https://www.adafruit.com/product/3931

# Waterproofing
I bought a $2 bottle of clear nail polish from the dollar store. If any parts fail, I'll let you know.

# Setup
TODO