# Allgemeines

Ein taster-Device repraesentiert einen Taster (kein Schalter!).

# Hardware

Der Taster wird an einen Input-Port des Controller-1612 angeschlossen und
zieht diesen im gedrueckten Zustand gegen Masse. Im ungedrueckten Zustand
ist liegen am Taster-Port 5V (durch den internen Pullup) an.

# EDS Konfiguration

    create taster
    set port 1
    set feature 0
    set gruppe 2
    exit

    | Feldname | Bit | Beschreibung                                                                | Belegung  
    | -------- | --- | ------------                                                                | --------  
    | port     |     | Nummer des Input-Ports, an dem der Taster angeschlossen ist                 | 0..15     
    | gruppe   |     | Gruppe, welche beim Versenden der TASTER_DOWN/TASTER_UP Frames gesetzt wird | 1..254    
    | feature  |     | Feature Byte, welches spezielle Konifgurationen ermoeglicht                 | default: 0
    |          | 0   | Entprellzeit: 1: 1000ms; 0: 30ms                                            | default: 0
    |          | 1   | Konfiguration als Rollladentaster AUF                                       | default: 0
    |          | 2   | Konfiguration als Rollladentaster AB                                        | default: 0
    |          | 3   | Flankenbetrieb: 1: Nur POWER_GROUP_ON Meldungen senden                      | default: 0
    |          | 4   | Flankenbetrieb: 2: Nur POWER_GROUP_OFF Meldungen senden                     | default: 0
