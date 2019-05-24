## MicroPython / I2C / SSD1306 / 128x32 OLED Display


https://www.aliexpress.com/item/0-91-inch-128x32-I2C-IIC-Serial-Blue-OLED-LCD-Display-Module-0-91-12832-SSD1306/32788923016.html?spm=a2g0s.9042311.0.0.27424c4dAdswoa


https://www.instructables.com/id/MicroPython-on-an-ESP32-Board-With-Integrated-SSD1/



```
$ sudo pip3 install adafruit-ampy
$ wget https://raw.githubusercontent.com/adafruit/micropython-adafruit-ssd1306/master/ssd1306.py
$ ampy --port /dev/tty.SLAB_USBtoUART --baud 115200 put ssd1306.py

```
