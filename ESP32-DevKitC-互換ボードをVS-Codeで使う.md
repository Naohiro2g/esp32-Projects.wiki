Board Config
*   Board: ESP32 Dev Board
*   PSRAM: Enabled
*   Partision Scheme: 4MB 
*   CPU Freq: 240MHz
*   Flash Mode: 80MHz
*   Flash Size: 4MB
*   Upload Speed: 921600
*   Core Debug Level: None
 
Programmer
* USBasp（設定できない？）


環境別実績

Macは、以下の環境でコーディング、ESP32に書き込み可能。
*  esp-idf
*  Arduino IDE
*  VS Code - PlatformIO - Arduino
*  VS Code - PlatformIO - esp32-idf
 
Windowsは、VS Code以外オッケー
*  esp-idf / msys32
*  Arduino IDE
*  VS Code - PlatformIO - Arduino 未確認
*  VS Code - PlatformIO - esp32-idf 未確認

WindowsのPlatformIOがhome開けない状態になったとき：
.platformio/penvを消してみるべし。