# Inbetriebnahme Kurzanleitung

1. Bootloader (BL) flashen:
 *  cd openHCAN/hcanbl
 *  make all
 *  make flash

2. Ein jungfreulicher "µC" hat die Adresse 1023. Daher kann ein Verbindung zu ihm wie folgt aufgebaut werden.
telican -c 1023 --arch atmega644  --ignore-type
Wichtig: 
 - Nur je einen neuen µC an den Bus schließen!
 - "--arch atmega644", da sonst "transport connection error: timeout while waiting for packet"

3. Boardtyp setzen: 
 *  "set ee 4 4" (fuer C1612)
 *  "set ee 4 5" (fuers UI)

4. hcan-address aendern zu 0161:
 *  telican -c 1023 --arch atmega644: 
 *  "set address 0161"

5. Loglevel setzen:
 *  "set sysloglevel 2"   (critical und error -Meldungen)

6. App flashen:
 *  cd openHCAN/firmwares/controllerboard-1612-v01
 *  make all
 *  make load adr=168

7. Übersicht verschaffen:
 *  hcan-discover zeigt die am Bus befindlichen Boards an.