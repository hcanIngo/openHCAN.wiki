# hcanhid - HCAN Hostinterface Daemon

Der hcanhid ist fuer die Frame-Kommunikation zwischen dem [hcand](hcand) und dem
[Hostinterface](hostinterface_v02) zustaendig. 

Bevor er gestartet werden kann, muss der [hcand](hcand) aktiv und das Hostinterface per USB angeschlossen sein.

Damit das Hostinterface immer den gleichen Device Namen im */dev* Verzeichnis erhaelt, kann
man das udev-System passend [einrichten](hcanhid-udev).

Hinweise, wie man den hcanhid ueber den init-Prozess starten laesst, finden sich in den
[Tips zum taeglichen Betrieb](taeglicherbetrieb).
