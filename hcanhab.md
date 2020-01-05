# hcanhab - openHAB-Integration für openHCAN

hcanhab stellt eine Umgebung zur Verfügung, um openHAB ![openhab-logo-top](https://cloud.githubusercontent.com/assets/4243148/11919441/4ed33364-a753-11e5-8b8d-279757a2a3f1.png) vollständig aufzusetzen.

Aus der installation.xml werden alle notwendigen Konfigurationsdateien erzeugt und auf das Zielsystem aufgespielt. Wer loslegen möchte, der findet hier die Anleitung: [hcanhab](https://github.com/hcanIngo/openHCAN/tree/master/hcanhab2_mqtt).

OpenHAB eroeffnet diverse Moeglichkeiten zur Erweiterung der Haussteuerung und bietet verschiedene Bedienoberflaechen (siehe [openHAB](http://www.openhab.org/)).  

Bsp. RGB-Band die durch hcanhab2 generiert ist:
![RgbBand_ws2812b](https://user-images.githubusercontent.com/4243148/71780122-f9d50380-2fbe-11ea-8a57-b40ac3862957.png)


[hcanhab2-Installation](https://github.com/hcanIngo/openHCAN/tree/master/hcanhab2_mqtt)

Seit OpenHab2 ist am Ende der Installation noch folgender manueller Schritt ueber PaperUI notwendig: Aktivierung von "Include Lagacy 1.x Bindings".

![Include_Lagacy 1 x Bindings](https://user-images.githubusercontent.com/4243148/71781837-783ba080-2fd3-11ea-8263-dde5cef045b6.png)


## OpenHab auf dem Pi vom Entwicklungs-PC aus kontrollieren
### OpenHab stoppen
    openHCAN/hcanhab$ make stop
    Stopping Open Home Automation Bus Daemon