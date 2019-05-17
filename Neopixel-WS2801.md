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
from time import sleep_ms
c = (255,255,255)
n=8
t=25
def demo(c=(255,255,255), n=8, t=25):
    while True:
        for i in range(n):
            for j in range(n):
                np[j] = (0, 0, 0)
            np[i % n] = (c[0], c[1], c[2])
            np.write()
            time.sleep_ms(t)
```

```
def clear(n=8):
    for j in range(n):
        np[j] = (0, 0, 0)
    np.write()

```


## how to run

```
demo()
demo((0,0,255), 16)
c = (255,0,0)
n=12
demo(c,n,t)
demo(n=16)
demo(t=100)
demo(c,12,50)
数値指定の引数の後に指定なし引数を書くとエラー。Non-keyword arg after keyword arg causes an error.
x  demo(c,n=16,t)
o  demo(c,n=12)
```

インデント付きのテキストを貼り付ける場合は、ペーストモードでないとダメ。ctrl-eで入り、ctrl-dで抜ける。
ただ、長いのを貼り付けると、受信が間に合わない感じでおかしくなる。
細切れに貼り付ける場合も関数定義を一気に貼り付ける必要あり。使えない。