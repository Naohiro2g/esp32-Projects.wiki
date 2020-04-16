## Crow PyBoard（赤いボード）のチェック

### REPL起動
```
ls -la /dev/tty.* でUSBインターフェースを探す。
screen /dev/tty.usbmodem1412  115200

MicroPython v1.9.1 on 2017-06-11; PYBv1.1 with STM32F405RG
Type "help()" for more information.
>>>

```


### コマンド

help()

```
Control commands:
  CTRL-A        -- on a blank line, enter raw REPL mode
  CTRL-B        -- on a blank line, enter normal REPL mode
  CTRL-C        -- interrupt a running program
  CTRL-D        -- on a blank line, do a soft reset of the board
  CTRL-E        -- on a blank line, enter paste mode

CTRL-Dでソフトリセット
CTRL-Eで複数行のコピペ
```

### 抜け方
ctrl-ak --> Really kill this window [y/n]
yで抜ける。

## ファームウェアを探す Ver1.0用
```
開発はここで。
https://github.com/micropython/micropython

https://micropython.org/download#pyboard
Firmware suitable for PYBv1.0 boards:

standard: v1.11-194-g3d02ebb4e (latest) ; v1.11 ; v1.10 ; v1.9.4 ; v1.9.3 ; v1.9.2 ; v1.9.1 ; v1.9 ; v1.8.7 ;
double FP: v1.11-194-g3d02ebb4e (latest) ; v1.11 ; v1.10 ; v1.9.4 ; v1.9.3 ; v1.9.2 ;
threading: v1.11-194-g3d02ebb4e (latest) ; v1.11 ; v1.10 ; v1.9.4 ; v1.9.3 ; v1.9.2 ;
double FP + threading: v1.11-194-g3d02ebb4e (latest) ; v1.11 ; v1.10 ; v1.9.4 ; v1.9.3 ; v1.9.2 ;
network: v1.11-194-g3d02ebb4e (latest) ; v1.11 ; v1.10 ; v1.9.4 ; v1.9.3 ; v1.9.2 ; v1.9.1 ; v1.9 ; v1.8.7 ;
```

色々種類があるが、わからない。。


## 情報
Crow PyBoard Ver1.0

http://nekomemo2.site/?search=pyboard


https://www.elecrow.com/wiki/index.php?title=Crow_Pyboard

https://www.elecrow.com/crow-pyboard.html



PyBD-D

https://store.micropython.org/category/pyboard%20D-series

https://japan.techrepublic.com/article/35134836.htm