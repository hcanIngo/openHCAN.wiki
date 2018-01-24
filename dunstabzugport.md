# Allgemeines

Sofern man eine offene Feuerstelle betreibt, ist es Vorschrift, einen
Dunstabzug nur zu sperren, solange kein Fenster offen ist. Damit wird
verhindert, dass der Unterdruck im Raum die Rauchgase am Aufstieg in den Kamin
hintert.

Das Dunstabzug-Device steuert einen Ausgang/Relais in Abhaengigkeit
von 2 Reedkontakten; mindestens einer der beiden muss offen sein, damit
die Dunstabzugshaube Strom bekommt.

# EDS Konfiguration

    create dunstabzugport
    set port 10
    set reed_gruppe0 92
    set reed_gruppe1 94
    set freischalt_taster 233
    set freischalt_zeit 60
    exit


Feldname          | Bit | Beschreibung                                          
--------          | --- | ------------                                           
port              |     | Ausgang, an dem das Relais angeschlossen ist           
reed_gruppe0      |     | Reekontakt-Gruppe                                      
reed_gruppe1      |     | Reekontakt-Gruppe                                      
freischalt_taster |     | Taster, der eine temporaere Freischaltung ermoeglicht  
freischalt_zeit   |     | Anzahl der Minuten der Freischaltung


# Wichtig!

Das dunstabzugport-Device ist aktuell im Ordner DevicePool. Das heisst, wenn man dass verwenden will, muss man die beiden Dateien (dunstabzugport.c und dunstabzugport.h) vor dem kompilieren in den uebergeordneten Ordner verschieben:

`mv firmwares/controllerboard/devices/devicePool/dunstabzugport.* firmwares/controllerboard/devices/`

danach `make alles` ausführen