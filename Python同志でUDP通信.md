UDP通信（はだメモ）

### PC上からESPにメッセージを送る

code:udpsend.py
```
 import socket
 
 dstip = "192.168.11.5" #自分のESPのアドレスをみて変更する
 dstport = 8086
 message = b"from MacBook"
 
 sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
 sock.sendto(message, (dstip, dstport))
```

### ESP32用サーバプログラム
これの前に  `wifi.py` を呼ぶ必要がある

code:udpserv.py
```
 import usocket as socket
 from machine import Pin
 port = 8086
 s=socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
 s.bind(('0.0.0.0',port)) 
 print('waiting...')
 state = 0
 pin = Pin(32,Pin.OUT)
 pin.value(0)
 while True:   
     data,addr=s.recvfrom(1024)
     print('received:',data,'from',addr)
     if state==0:
         state = 1
     else:
         state = 0
     pin.value(state)
``` 

### 実行方法：
-	udpserv.pyとwifi.pyをampyでputしておく．
-	teratermで Micropythonにログインして実行する

code:exec
```
 >>> import wifi
 >>> wifi.do_connect()
 >>> import udpserv
```




## Remote Sensors Protocol関連メモ

http://qml.610t.org/FreeBSD/ScratchBSD.html
https://scrapbox.io/BSD/うち、やっぱ、Scratch_Remote_Sensorが、むっちゃ好っきゃねん


http://nomolk.hatenablog.com/entry/2018/07/09/223000
https://gist.github.com/nomolk/78ecc63b7a564ac0cb15f206e05647fb


mBlock3
http://www.mblock.cc/mblock-software/
https://dl.makeblock.com/mBlock_mac_V3.4.12.zip

