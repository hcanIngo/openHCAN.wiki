# WS2812b
hiermit lassen sich die RGB LED Baender mit dem WS2812b Chip ansteuern.

## ACHTUNG das Device ist noch in der Entwicklung. Auch diese Doku wird noch erweitert.

# Hardware
Das WS2812b hat 3 Pins, VCC+DATA+GND  
DATA wird am jeweiligen Outpin angeschlossen.  
**Aber nur direkt am MCU! Das WS2812b vertraegt nur 5V!**  
Die Versorungsspannung muss durch ein geeignetes Netzteil bereitgestellt werden.  
**Der LM2574 auf dem Controllerboard kann den noetigen Strom nicht liefern!**  
  
Achtung, es wurde bisher nur am ATMEGA328p mit 16MHz getestet!  

# EDS Konfiguration

    create ws2812b
    set feature 0
    set gruppe0 30
    set gruppe1 255
    set gruppe2 255
    set poti_helligkeits_gruppe 255
    set poti_farb_gruppe 255
    set port 1
    set anzLEDs 30
    set mute 255
    exit

| Feldname                | Bit | Beschreibung                                                                     | Belegung      |
| --------                | --- | ------------                                                                     | -------       |
| feature                 |     | noch unbenutzt                                                                   | default: 0    |
| gruppe0..2              |     | Gruppen-IDs, siehe Funktionsbeschreibung                                         | 1..255; Ersatzwert: 255|
| poti_helligkeits_gruppe |     | Gruppen-ID des des Potis um die Helligkeit zu regeln                             | 1..255; Ersatzwert: 255|
| poti_farb_gruppe        |     | Gruppen-ID des des Potis um die Farbe zu regeln                                  | 1..255; Ersatzwert: 255|
| port                    |     | Nummer des Output-Ports, an dem das ws2812b angeschlossen ist (PORTD)            | 0..11         |
| anzLEDs                 |     | Anzahl der LEDs                                                                  | 1..255 |
| mute                    |     | Gruppen-ID ueber den dieses Device de-/aktiviert wird                            | 1..255; Ersatzwert: 255 |


# Funktionsbeschreibung

Das WS2812b reagiert folgendermassen:

## TASTER_DOWN
Falls eine Gruppe der Gruppen-Felder gleich der Gruppe im Frame ist, toggled er  
(aendert seinen Zustand); d.h. war es aus, so schaltet es ein und umgekehrt.

## WS2812B_SEND
hier ist eine direkte Steuerung moeglich  
aktuell nur über den control mode von telican  
`send 5 125 <gruppe> <pattern> <ROT> <GRUEN> <BLAU> <BenutzeLEDs>`

z.B. alle LED's dunkel gruen: `send 5 125 30 1 0 100 0 1`

Parameter|Beschreibung
---------|------------
HES  |  
WS2812B_SEND  |
gruppe  |
Pattern  |  1 = Nicht gewaehlte LEDs gehen aus; 2 = Nicht gewaehlte LEDs bleiben an
R  |  Wert fuer Rot (uint8_t)     ===> [RGB-Farbtabelle](http://www.farb-tabelle.de/de/farbtabelle.htm)
G  |  Wert fuer Gruen (uint8_t)
B  |  Wert fuer Blau (uint8_t)
BenutzeLEDsPattern  |  1 = Jede LED; 2 = jede zweite LED; 3 = jede dritte LED, usw.


## per Poti's
Man definiert zwei Potis.  
Mit dem einen wird die Farbe gewählt. Funktioniert wie beim [Multitaster](multitaster)  
Mit dem anderen wird die jeweilige Helligkeit eingestellt.  
Dadurch ist es auch möglich Farben zu mischen.  
Also man stellt den einen Poti auf Rot und dreht den zweiten auf 50%  
Danach den einen auf Grün und den anderen auf 100%  
Das ergibt dann Violett