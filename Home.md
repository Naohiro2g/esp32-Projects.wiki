## esp32 Projects (mainly in MicroPython than Arduino)

### Development Boards
 - TTGO T-Camera with mic 20190228-v16]
    - https://github.com/Naohiro2g/TTGO-esp32-camera-series
    - https://tomono.tokyo/?s=ttgo
 - Crow PyBoard v1.0
 - ESP-WROOM-32 (ver1.0) Dev Board  or "DOIT ESP32 Dev Kit"
    - Neopixel 
 - Maixduino Kit

### Development Environment
#### tools
 - esptool
 - ampy (Adafruit MicroPython Tool)
    - https://github.com/scientifichackers/ampy
    - https://pypi.org/project/adafruit-ampy/
      ```sudo pip3 install adafruit-ampy```
```
ampy --port=/dev/tty.SLAB_USBtoUART ls
export AMPY_PORT="/dev/tty.SLAB_USBtoUART"
ampy ls

Commands:
  ls     List contents of a directory on the board.
  mkdir  Create a directory on the board.
  rm     Remove a file from the board.
  rmdir  Forcefully remove a folder and all its children from the board.
  get    Retrieve a file from the board.
  put    Put a file or folder and its contents on the board.
  run    Run a script and print its output. 
  reset  Perform soft reset/reboot of the board.

```

 - 
#### MicroPython
 - VS Code + Pymakr extension (for PyCom boards but also usable for others)
 - Thonny (active development)
 - mu-editor
 - uPyCraft IDE (made in China, no update in two years)
#### C++
 - ESP-IDF
 - Arduino IDE
 - VS Code + PlatformIO (ESP-IDF, Arduino)
