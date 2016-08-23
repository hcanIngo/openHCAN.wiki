Ein Schalter ist einem Taster sehr ähnlich. Ein Schalter wird im Gegensatz zu einem Taster nach Betätigung nicht automatisch wieder in seine ursprünglich Lage zurückgeführt.
Anwendungsbeispiele: Türschalter, Unterputzbewegungsmelder [Pollin-Bewegungsmelder](Pollin-Bewegungsmelder) oder [Mini-Panasonic-Bewegungsmelder](Mini-Panasonic-Bewegungsmelder).
Zusätzlich ist es möglich den Schalter erst unterhalb einer konfigurierten Helligkeitsschwelle in Betrieb zu nehmen (z.B. um die Beleuchtung per Türschalter für eine Speisekammer mit Außenfenster automatisch zu steuern).

# EDS Konfiguration

    create schalter
    set port 14
    set feature 1 # invertieren
    set gruppe 45
    exit

Feldname | Bit | Beschreibung                                                                         | Belegung  
-------- | --- | ------------                                                                         | --------  
port     |     | Nummer des Input-Ports, an dem der Schalter angeschlossen ist                        | 0..15     
gruppe   |     | Gruppe, welche beim Versenden der POWER_GROUP_ON/POWER_GROUP_OFF Frames gesetzt wird | 1..254    
feature  |     | Feature Byte, welches spezielle Konifgurationen ermoeglicht                          | default: 0
         | 0   | Invertiert den am port gelesenen Zustand                                             | default: 0
         | 1   | Deaktiviert den internen Pullup am port                                              | default: 0




**__Schalter-Feature Bits (Aktivierung durch Setzen):__**
- Bit 0: 
- Bit 1: 
