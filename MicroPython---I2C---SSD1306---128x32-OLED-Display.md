## MicroPython / I2C / SSD1306 / 128x32 OLED Display


https://www.aliexpress.com/item/0-91-inch-128x32-I2C-IIC-Serial-Blue-OLED-LCD-Display-Module-0-91-12832-SSD1306/32788923016.html?spm=a2g0s.9042311.0.0.27424c4dAdswoa


https://www.instructables.com/id/MicroPython-on-an-ESP32-Board-With-Integrated-SSD1/



```
$ sudo pip3 install adafruit-ampy
$ wget https://raw.githubusercontent.com/adafruit/micropython-adafruit-ssd1306/master/ssd1306.py
$ ampy --port /dev/tty.SLAB_USBtoUART --baud 115200 put ssd1306.py


import machine, ssd1306, time
i2c = machine.I2C(scl=machine.Pin(21), sda=machine.Pin(22))
oled = ssd1306.SSD1306_I2C(128, 32, i2c)

oled.fill(0)
oled.text('  MicroPython  ', 0, 0)
oled.text(' in esp32 board', 0, 8)
oled.text(' 128 x 32 OLED ', 0, 16)
oled.text('SSD1306 Display', 0, 24)
oled.show()

oled.fill(0)
oled.text('1234567890123456', 0, 0)
oled.text('abcdefghijklmnop', 0, 8)
oled.text('qrstuvwxyz-=_+{}', 0, 16)
oled.text('~!@#$%^&*()<>?/:', 0, 24)
oled.show()

oled.fill(0)
oled.text('ABCDEFGHIJKLMNOP', 0, 0)
oled.text('QRSTUVWXYZ`~!@#$', 0, 8)
oled.text('%^&*()_+-={}[]|\\', 0, 16)
oled.text('<>,./?;:\'\"', 0, 24)
oled.show()

5x7フォント、16文字x4行、下と右に1ピクセル空き。"\"でエスケープできる。

え？、もう一行、出るのでは？という感じで、下の方が空いてる。
gjpqyは、下1ピクセルを使う。4はバグってる？　全体が1ピクセル右にズレて表示される。
```

```
def contrastTest(t=10, inv=0):

    oled.fill(0)
    oled.show()
    oled.text('1234567890123456', 0, 0)
    oled.text('abcdefghijklmnop', 0, 8)
    oled.text('qrstuvwxyz-=_+{}', 0, 16)
    oled.text('contrast:       ', 0, 24)
    oled.invert(inv)
    while True:
        for c in range(256):
            oled.contrast(c)
            oled.text('{:>3}'.format(str(c)), 6 * 12, 24, 1)
            oled.show()
            time.sleep_ms(t)
            oled.text('{:>3}'.format(str(c)), 6 * 12, 24, 0)

# usage:
#     contrastTest(10, 1) # 10ms interval, inverted
#     contrastTest(50, 0) # 50ms interval, non-inverted
```

```
def scrollTest(t=20, x=1, y=0):

    oled.invert(1)
    oled.fill(0)
    oled.text('1234567890123456', 0, 0)
    oled.text('abcdefghijklmnop', 0, 8)
    oled.text('qrstuvwxyz-=_+{}', 0, 16)
    oled.text('~!@#$%^&*()<>?/:', 0, 24)
    oled.show()
    time.sleep(1)
    for i in range(128/(abs(x)+abs(y))):
        oled.scroll(x, y)
        oled.show()
        time.sleep_ms(t)
    oled.invert(0)

# usage: scrollTest(1)

```

```
adafruit-ssd1306ライブラリの使い方

# text()でフレームバッファに文字をレンダリングしておき、show()で更新。
# ピクセル単位、orで上書きされていくので、基本的には消してから書くことになる。

oled.text('string', x, y, color)
# color=1で点灯データを上書き。
# x,yは左上が(0,0)の座標系でピクセル指定。5x7フォントだと16列4行になる。
# 同じ文字列をcolor=0で消すとクリアできる。
oled.text('1234567890123456', 0, 16, 1) # フレームバッファに書いて、
oled.show()                             # 表示
oled.text('1234567890123456', 0, 16, 0) # フレームバッファから消して、
oled.show()                             # 表示

oled.pixel(x, y, color)
# フレームバッファの座標(x, y)のピクセルを点灯（color＝1）あるいは
# 消灯（color＝0）にする。

oled.fill(0)     # フレームバッファのピクセルを全て消灯状態へ
oled.fill(1)     # フレームバッファのピクセルを全て点灯状態へ

oled.show()      # フレームバッファを実際の表示に反映

# 以下、show()しなくても反映されるメソッド呼び出し
oled.contrast(0) # コントラスト 0-255
oled.invert(1)   # 反転表示へ
oled.invert(0)   # 非反転表示へ
oled.scroll(dx, dy) # スクロール
# ただし、スクロールしたピクセル分を消さないと後に残る。
oled.poweroff()  # 電源オフ

```