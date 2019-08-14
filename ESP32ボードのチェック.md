## ESP32ボードのチェック

### REPL起動
```
ls -la /dev/tty.* でUSBインターフェースを探す。
ESP32DEV、TTGO-Camera
screen /dev/tty.SLAB_USBtoUART  115200

MPY: soft reboot
MicroPython v1.11 on 2019-05-29; ESP32 module with ESP32
Type "help()" for more information.
>>>

```

## REPLでボード上のLEDを点灯／消灯
```

>>> import machine
>>> pin2 = machine.Pin(2, machine.Pin.OUT)
>>> pin2.value(1)
>>> pin2.value(0)
```
