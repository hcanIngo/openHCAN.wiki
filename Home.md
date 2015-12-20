# openHCAN Wiki

![logo](https://cloud.githubusercontent.com/assets/4243148/11906546/aa26f62e-a5cd-11e5-9f51-9ae772fecefe.jpg)

Das openHCAN Wiki enthaelt die Haupt-Dokumentation (neben dem Quelltext).


# New @ 2015:
- Hostinterfaces-Ersatz durch den Bananapi ([Bananapi als Hostinterface](https://github.com/hcanIngo/openHCAN/wiki/bananapi-hi))
- Openhab-Integration ([hcanhab](https://github.com/hcanIngo/openHCAN/wiki/hcanhab))
- Unterputz-Boards: 
  * [C1612-SMD](https://github.com/hcanIngo/openHCAN/wiki/controller_1612_smd)
  * [Rolladenboard](https://github.com/hcanIngo/openHCAN/wiki/rolladenboard)

# New @ 2014:
- DCF77-Modul für das C1612-Board

# New @ 2013:
- libhcandata: Implementiert Frame-Logging in HCAN Dump Files
- [hcanswd](hcanswd): HCAN Storage Writer Daemon; zustaendig, um Frames zu loggen
- [hcandq](hcandq): HCAN Data Query; ein Abfragetool, mit dem man die geloggten Frames gefiltert abrufen kann; ein Anwenungsbeispiel sind Temperatur-Graphiken
- [OAP](OAP): Object Access Protocol; ein generisches Protokoll fuer den Zugriff auf komplexere Devices
- [mkuserpanelconf](mkuserpanelconf): ein Script, welches Bedienfeld Configs erleichert
- [check_hcan](check_hcan): ein Nagios-Plugin, mit dem eine HCAN Installation ueberwacht werden kann

## Verbesserungen, Erweiterungen, Bugfixes
*  Firmware Controller-1612
    * Reedkontakte senden REEDKONTAKT_STATE_CHANGE Frames
    * Heizungen um HCAN-Frames zum Editieren ausgestattet (Vorbereitungen für GUI)
    * Heizungen fuehren nun automatisch einmal pro Woche eine Ventilbewegung durch; damit wird das Festsetzen der Ventile verhindert
    * Dunstabzugssteuerung: Oder-Verknuepfung von 2 Reedkontakten
    * [Inkrementelles Flashen](incflash) (experimental)
    

*  [telican](telican) & libhcan++
    * *dump ee `<address>`*
    * *show conf* ist effizienter und damit schneller
    * *set sysloglevel `<level>`* hilft beim Debuggen
    * libhcan++ ist auf dynamisches Laufzeit-Laden der eds-definitions.xml umgebaut
    * HCAND_ADDRESS Environment Variable gibt die IP-Adresse des Rechners an, auf dem hcand und hcanaddressd laufen
    * telican Control-Modus: es koennen nun die Stati von Lampen, Reedkontakten, Rollaeden und Heizungen abgefragt und Lampen, Rollaeden und Heizungen gesteuert werden