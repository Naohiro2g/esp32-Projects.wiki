# MicroPython 4-digit 7-segemt LED TM1637

（使った）
https://pypi.org/project/micropython-tm1637/
（参考）
https://github.com/mcauser/micropython-tm1637

```
wget https://files.pythonhosted.org/packages/d5/01/c8203493f3bb7af620813f9b9f11343a364649c313d3907ac405988a793a/micropython-tm1637-1.3.0.tar.gz
tar -zxfv micropython-tm1637-1.3.0.tar.gz
cd micropython-tm1637-1.3.0
ampy --port /dev/tty.SLAB_USBtoUART --baud 115200 put tm1637.py
```

```
from machine import Pin
import tm1637, time

disp = tm1637.TM1637(clk=Pin(21), dio=Pin(22), brightness=7)
disp.number(1234)
disp.hex(255)
disp.hex(65535)
disp.temperature(23)
disp.temperature(123)
disp.temperature(-23)
disp.temperature(-2)
disp.show('abcd')

decimal point表示への道　8個目のセグメント(0x80)を点灯させる。
disp.write((0x06+0x80,0x5b,0x3f+0x80,0x7f),0) # 1.20.8

disp.numberDec(123.4) を作りたいですな。


```