## Connection

WS2801 |ESP32  |external power 
-------|-------|--------------
GND    |GND    |
DIN    |IO23   |
4-7VDC |(3.3V) |3.3V or 5.0V (4-4.7V)
GND    |       |GND

It just works at 3.3V from ESP32 module but it's better to use external power source. BTW, its brightness is too high even at 3.3V.

## Potential problem about the power supply voltage

1. The blue LED needs 3.2-3.4V according to the datasheet. You might be in trouble someday with different lot of the WS2801.
2. If Vcc was 5.0V, control signal needs 70% of Vcc, which is 3.5V. It means 3.3V output from ESP32 is not sufficient.
3. 4.7V as Vcc is at the highest and suitable voltage for 3.3V data input.
4. A diode at the power line can drop 0.5V-1V from 5V, 4-4.7V would be enough for the blue LED, too.

## Code

https://docs.micropython.org/en/latest/esp32/quickref.html#neopixel-driver

https://micropython-docs-ja.readthedocs.io/ja/latest/esp32/quickref.html#neopixel-driver

```
from machine import Pin
from neopixel import NeoPixel

pin = Pin(23, Pin.OUT)  # set GPIO23 to output to drive NeoPixels
np = NeoPixel(pin, 23)   # create NeoPixel driver on GPIO23 for 8 pixels
np[0] = (255, 255, 255) # set the first pixel to white
np.write()              # write data to all pixels


r, g, b = np[0]         # get the color the pixel
n = np.n                # get the number of pixels
```

```
np[0] = (255, 0, 0)
np[1] = (255, 255, 0)
np[2] = (0, 255, 0)
np[3] = (0, 255, 255)
np[4] = (0, 0, 255)
np[5] = (255, 0, 255)
np[6] = (255, 0, 0)
np[7] = (255, 255, 255)
np.write()

```

### 関数定義をコピペで？

```
import time
c = (255,255,255)
n=8
t=25
def wipe(n=8, c=(255,255,255), t=25):
    while True:
        for i in range(n):
            for j in range(n):
                np[j] = (0, 0, 0)
            np[i] = (c[0], c[1], c[2])
            np.write()
            time.sleep_ms(t)
```

```
def clear(n=8):
    for j in range(n):
        np[j] = (0, 0, 0)
    np.write()

```


```
def wheel(pos):
    if pos < 85:
        return (pos * 3, 255 - pos * 3, 0)
    elif pos < 170:
        pos -= 85
        return (255 - pos * 3, 0, pos * 3)
    else:
        pos -= 170
        return (0, pos * 3, 255 - pos * 3)

def rainbow(n=8, freq=100, br=20, t=2):
    while True:
        for j in range(256):
            for i in range(n):
                r,g,b = wheel((int(i * (freq * 2.56 ) / n) + j) % 255)
                np[i] = (int(r * br / 100.0), int(g * br / 100.0), int(b * br / 100.0))
            np.write()
            time.sleep_ms(t)

```




## how to run

```
rainbow()
rainbow(n=8,freq=100,br=10,t=1)
rainbow(n=16,freq=2,br=10,t=1)

wipe()
wipe(16, (0,0,255))
c = (255,0,0)
n=12
wipe(n,c,t)
wipe(n=16)
wipe(t=100)
wipe(12,c,50)
数値指定の引数の後に指定なし引数を書くとエラー。
Non-keyword arg after keyword arg causes an error.
x  wipe(n=16,t)
o  wipe(n=12)
```

インデント付きのテキストを貼り付ける場合は、ペーストモードでないとダメ。ctrl-eで入り、ctrl-dで抜ける。
ただ、長いのを貼り付けると、受信が間に合わない感じでおかしくなる。
細切れに貼り付ける場合も関数定義を一気に貼り付ける必要あり。使えない。