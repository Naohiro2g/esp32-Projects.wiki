## Connection

esp32 | WS2801
------|------
IO0   | DIN
3.3V  | 4-7VDC
GND   | GND

## Code

```
from machine import Pin
from neopixel import NeoPixel

pin = Pin(0, Pin.OUT)   # set GPIO0 to output to drive NeoPixels
np = NeoPixel(pin, 8)   # create NeoPixel driver on GPIO0 for 8 pixels
np[0] = (255, 255, 255) # set the first pixel to white
np.write()              # write data to all pixels


r, g, b = np[0]         # get first pixel colour
```

```
np[0] = (255, 255, 255)
np[0] = (255, 255, 255)
np[0] = (255, 255, 255)
```