- https://github.com/scientifichackers/ampy
- https://pypi.org/project/adafruit-ampy/

## installation
```
sudo pip3 install adafruit-ampy
```

## usage

AMPY_DELAY=0.5 seems important.

```
ampy --port=/dev/tty.SLAB_USBtoUART ls
or
export AMPY_PORT="/dev/tty.SLAB_USBtoUART"
export AMPY_BAUD=115200
export AMPY_DELAY=0.5

env |grep AMPY
AMPY_DELAY=0.5
AMPY_PORT=/dev/tty.SLAB_USBtoUART
AMPY_BAUD=115200

ampy ls


Commands:
  ls     List contents of a directory on the board.
         ボード上（のディレクトリ）のリスト
  mkdir  Create a directory on the board.
         ボード上にディレクトリを作成
  rm     Remove a file from the board.
         ボードのファイルを削除
  rmdir  Forcefully remove a folder and all its children from the board.
         ボードのフォルダーを中身ごと削除
  get    Retrieve a file from the board.
         ボードのファイルを削除
  put    Put a file or folder and its contents on the board.
         ボード上にファイルやフォルダを転送
  run    Run a script and print its output. 
         スクリプトを実行、出力
  reset  Perform soft reset/reboot of the board.
         ボードのソフトリセット／リブートを実行
```