https://github.com/espressif/esptool

esptool.py flash_id

以下のようにポート指定するか、環境変数ESPTOOL_PORTにセットしておく。
-p /dev/cu.SLAB_USBtoUART

v2.4からは、ポートの自動スキャンがあり、指定しなくても自動的につながる。

初期接続時ボーレートは115200bps固定。コマンドラインでの-bオプションあるいは環境変数ESPTOOL_BAUDでの指定は、接続後のデータ転送時に使われる。-b 230400, 460800, -b 921600, -b 1500000など設定可能。ボードによって設計／実力値が違う。




