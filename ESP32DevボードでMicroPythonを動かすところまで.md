### USBポートは見えているが、resource busyになったら、

screen -list
残っているscreenセッションがあったら、復活して殺す。

screen -r 1998

ctrl-a k yes

## とりあえずつないでみる場合はこれ。
screen /dev/tty.SLAB_USBtoUART 115200

```
まっさらの場合、REPLではなくてSSC、Simple Serial Commandのプロンプトが表示される。

:>

コマンド例
reboot
op -Q          # Query WiFi mode
op -S -o 1     # STA     Station mode 
op -S -o 2     # AP      Access Point mode
op -S -o 3     # STA+AP 

```

## MicroPythonのファームをダウンロード

https://micropython.org/download#esp32

Standard版とSPIRAMサポート版があり、Standard版には、安定板、最新版（メインブランチ、Bluetooth版、ppp-修正版など）がある。

2020-03-02 ESP-IDF3.xベース版とESP-IDF4.xベース版がある。ただし、4.xベース版はWiFi/LAN/PPPが使えるバージョンがない。Bluetoothは使える。3.xベース版は、すべて使える。

2020-03-17 メモ v1.12からI2Cドライバーにハードウェア版が追加。

i2c = I2C(0, scl=Pin(22), sda=Pin(21)) というように0か1を指定。

ただし、デフォルトが謎設定のため、i2c = I2C(0)と書くと、scl=18, sda=19となる。

```
#define I2C_0_DEFAULT_SCL (GPIO_NUM_18)
#define I2C_0_DEFAULT_SDA (GPIO_NUM_19)
#define I2C_1_DEFAULT_SCL (GPIO_NUM_25)
#define I2C_1_DEFAULT_SDA (GPIO_NUM_26)
```

Standard firmware:
 - esp32-ppp-fix.bin (latest)
 - esp32-bluetooth.bin
 - esp32-20190529-v1.11.bin
 - esp32-20190524-v1.10-382-g2762f323b.bin
 - esp32-20190125-v1.10.bin
 - esp32-20180511-v1.9.4.bin

Firmware with SPIRAM support:
 - esp32spiram-20190524-v1.10-382-g2762f323b.bin (latest)
 - esp32spiram-20190529-v1.11.bin
 - esp32spiram-20190125-v1.10.bin

とりあえず、標準ー安定版か、メインブランチー最新版で良いでしょう。


## ファームをESPボードに焼く 

### ESPボードがつながっているポートを確認する。

```
ls /dev/tty.*

/dev/tty.Bluetooth-Incoming-Port
/dev/tty.SLAB_USBtoUART
：
：

/dev/tty.SLAB_USBtoUARTですな。
esp32ボードにSilicon LabのCP2102 USB to UART Bridge Controllerが載ってる場合。ポートが見つからないときはドライバーをインストールする必要がある。
https://jp.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers

```

### Flashの消去

初めてMicroPythonのファームを焼くときは、まずFLashを消去する。

```
esptool.py --chip esp32 --port /dev/tty.SLAB_USBtoUART erase_flash
```

### ファームの書き込み

好きなバージョンを選んでファームを焼く。

```
esptool.py --chip esp32 --port /dev/tty.SLAB_USBtoUART --baud 460800 write_flash -z 0x1000 bin-file-name-here

例えば、標準安定板（2019年1月25日、V1.10）

esptool.py --chip esp32 --port /dev/tty.SLAB_USBtoUART --baud 460800 write_flash -z 0x1000 esp32-20190125-v1.10.bin


メインブランチ最新版（2019年5月24日）

esptool.py --chip esp32 --port /dev/tty.SLAB_USBtoUART --baud 460800 write_flash -z 0x1000 esp32-20190524-v1.10-382-g2762f323b.bin
```

## Macのターミナルから接続確認

```
screen /dev/tty.SLAB_USBtoUART 115200

>>>

REPLが起動。ctrl-Dでソフトリブートする

MPY: soft reboot
MicroPython v1.10-382-g2762f323b on 2019-05-24; ESP32 module with ESP32
Type "help()" for more information.
>>>

```


### help()で概要を確認

```
>>> help()
Welcome to MicroPython on the ESP32!

For generic online docs please visit http://docs.micropython.org/

For access to the hardware use the 'machine' module:

import machine
pin12 = machine.Pin(12, machine.Pin.OUT)
pin12.value(1)
pin13 = machine.Pin(13, machine.Pin.IN, machine.Pin.PULL_UP)
print(pin13.value())
i2c = machine.I2C(scl=machine.Pin(21), sda=machine.Pin(22))
i2c.scan()
i2c.writeto(addr, b'1234')
i2c.readfrom(addr, 4)

Basic WiFi configuration:

import network
sta_if = network.WLAN(network.STA_IF); sta_if.active(True)
sta_if.scan()                             # Scan for available access points
sta_if.connect("<AP_name>", "<password>") # Connect to an AP
sta_if.isconnected()                      # Check for successful connection

Control commands:
  CTRL-A        -- on a blank line, enter raw REPL mode
  CTRL-B        -- on a blank line, enter normal REPL mode
  CTRL-C        -- interrupt a running program
  CTRL-D        -- on a blank line, do a soft reset of the board
  CTRL-E        -- on a blank line, enter paste mode

For further help on a specific object, type help(obj)
For a list of available modules, type help('modules')

```

## REPLから抜けるとき
```
CTRL-A K でReally kill this window [y/n] --> yで。
```



オンラインドキュメント

http://docs.micropython.org/en/latest/


参考
https://kokensha.xyz/electronics/try-micropython-on-esp32/#i