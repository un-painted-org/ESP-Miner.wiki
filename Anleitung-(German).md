An der Anleitung kann ich mal arbeiten ;) Aber warum warten?

## Flashing

> [!NOTE]
> Wenn Du von v2.3.3-TCH-LV07 zu dieser Firmware wechselst, ist OTA-Flashing mit `esp-miner.bin` und `www.bin` möglich, da die cvs-Datei kompatibel ist. Das Update kann also übers das AxeOS-Menu *Settings* gemacht werden.

Kurz gefasst:
* USB-Adpater UART (CP2104 oder so ähnlich) auf dem PC installieren, falls nötig. Wenn der USB-Adapter eingesteckt ist, muss ein COM-Port verfügbar sein.
  * Unter Windows musst du den Treiber für den CP210x installieren: https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads
* Ground vom Adapter mit Ground vom ESP-Pin verbinden. Dann Adapter-TX mit `P_RX` und Adapter-RX mit `P_TX` übers Kreuz verbinden. Allenfalls mit einer [Klemme](https://github.com/un-painted-org/ESP-Miner/wiki/Lucky-Clamp-for-Lucky-Miner-LV06)
  > Siehe die 6 ESP32-Pins oben links
  > <br/><img src="https://github.com/user-attachments/assets/909fd49b-3617-445c-a3c8-8700189f1844" width="400" > 


* 12V-Stromversorgung des LV07 aktivieren
* Damit der ESP32 flashbar wird, musst du in den Boot Modus wechseln: GPIO0 (`IO0` auf dem LV07) auf dem ESP32 mit Ground (`GND` auf dem LV07)  verbinden. Dann Reset-Taste auf der Hinterseite des LV07 mit einer Büroklammer drücken. Erst danach die Erdung von GPIO0 lösen.
  > Auf dem Bild unten sieht man unten rechts den Reset-Knopf.
  > <br/>
  > <img src="https://github.com/user-attachments/assets/5b5e376e-10df-4214-899c-5876939dc439" width="400" > 


* Nun kommt entweder der **Web Flasher** oder das **bitaxetool** zum Zuge: 
  * Option **Web Flasher** (empfohlen): 
    * direkt über Chrome-basierten Browser flashen ohne lokale Installationen: https://un-painted-org.github.io/bitaxe-web-flasher/
    * warten bis der Web Flasher das erfolgreiche Flashen quittiert. Danach startet der LV07 in den lokalen Hotspot-Modus wie alle Bitaxe im Werkzustand. 

  * Option **bitaxetool**:
    * Firmware und CVS herunterladen von https://github.com/un-painted-org/ESP-Miner/releases/ (nimm dort den neusten verfügbaren Release)
    * CVS anpassen: WLAN, Pool (URL, Port, auch für Fallback), BTC-Adresse mit Workername
    * falls nötig:
      * Python installieren: https://www.python.org/downloads/windows/ -> Stable Releases
      * pip gemäss https://pip.pypa.io/en/stable/installation/ installieren
    * bitaxetool installieren gemäss https://osmu.wiki/axeos/install-onto-bitaxe/#2-bitaxetool

    * `bitaxetool /dev/ttyUSB0 -c config-lv07.cvs -f esp-miner-factory-lv07-v2.4.5_LV07-v1.0.bin` (COM-Port anpassen oder unter Windows weglassen)
    * warten, dann LV07 resetten oder kurz stromlos machen. Danach verbindet sich der LV07 automatisch mit dem im CVS definierten WLAN. 



Viel Spass!

## Weg zurück ins LuckyMiner-Land
Dazu müsstest du von deinem LV07 die Original-Firmware dumpen oder von irgendwoher erhalten. Aber hier endet mein Support für diese geheime Firmare. Ich unterstütze gerne bei meiner OpenSource-Lösung.
