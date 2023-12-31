# Bedienfeld

Die Bedienfelder (auch Bedienpanels oder Userpanel genannt) sind
Unterputzbusknoten mit einem 16x2 Zeichen LCD und 8 Tastern. Sie werden
fuer verschiedene Dinge verwendet, wie z.B. Einstellen von Heizungsparameter,
Ausloesen von Rollaeden-Bewegungen oder Anzeigen von offenen Fenstern.

![bedienfeld-1](https://cloud.githubusercontent.com/assets/4243148/11914665/d5b9e85a-a686-11e5-8431-53ada3879471.jpg)

Die Bedienfelder sind "Doppeldecker" aus einer unteren Platine mit dem
ATmega32/ATmega644p Controller,der CAN Bus Anbindung, der Stromversorgung etc und einer
oberen Platine mit dem LCD und den Tastern. Beide Platinen sind ueber ein
Flachbandkabel verbunden.  Die Hintergrundbeleuchtung des LCD kann per Software
gedimmt werden. Die Abbildung zeigt ein Bedienfeld in einer Unterputzdose
(Breite x Hoehe x Tiefe: 10cm x 10cm x 6cm). Die Frontplatte kann aus
unterschiedlichen Materialen gefertigt sein und ist massgeblich fuer die
Optik im eingebauten Zustand verantwortlich.

![bedienfeld-2](https://cloud.githubusercontent.com/assets/4243148/11914666/d5baffec-a686-11e5-9c33-76eae17d5d8c.jpg)

Von der Software her ist ein Bedienfeld einem Controller-1612 sehr aehnlich:
der Grossteil des EEPROM des ATmega32/ATmega644p wird fuer das EDS verwendet; per
[telican](telican) kann dann eine Konfiguration editiert werden. Siehe auch [telican-Tutorial](telican-tutorial).

Die Konfiguration beschreibt eine Baumstruktur aus sogenannten Pages (Seiten).
Eine Page wird vom Bedienfeld angezeigt. Durch Duecken von Tasten kann eine
andere Seite aufgerufen und angezeigt werden.

![bedienfeld-3](https://cloud.githubusercontent.com/assets/4243148/11914664/d5b9a160-a686-11e5-96d9-9a8ae38ed7f5.jpg)

Die Steuerung mit den Tasten sieht im Normalfall folgendermassen aus:


*  OK: bei einer Menueseite wird auf die Seite gesprungen, deren Name das Display gerade anzeigt. Diese "Links" sollten per Konvention immer "Seitename.." sein. Der ".." soll signalisieren, dass es hier weitergeht.  Falls ein Paramter editierbar ist, so beginnt OK die Editierung bzw. schliesst sie ab

*  ESC: springt auf die naechst hoehere Seite in der baumartigen Hirarchie oder verwirft eine Parameterveraenderung 

*  UP: springt einen Eintrag in einer Menueliste nach oben oder veringert den Wert eines Parameters

*  DOWN: springt einen Eintrag in einer Menueliste weiter nach unten oder erhoeht den Wert eines Parameters

*  ein kurzer Druck auf eine F-Taste springt an die hinter der Taste gespeicherte Page

*  ein langer Druck auf eine F-Taste  speichert die aktuell angezeigte Page auf der F-Taste

Ein Konfigurationsbeispiel:

    # dies ist noetig, damit die Shortcuts gespeichert werden koennen;
    # es ist Speicherplatz fuer 8 Tasten vorgesehen, bisher werden nur
    # 4 verwendet.
    create userpanel_shortcuts
    set F1 255
    set F2 255
    set F3 255
    set F4 255
    set F5 255
    set F6 255
    set F7 255
    set F8 255
    exit
    
    # Es folgt die Menu-Struktur:
    create screensaver_page
    set page_id 1
    set parent_id 0
    set next_id 0
    set prev_id 0
    exit
    create dir_page
    set page_id 2
    set parent_id 1
    set next_id 3
    set prev_id 0
    set name Wohnen..
    exit
    create dir_page
    set page_id 3
    set parent_id 1
    set next_id 0
    set prev_id 2
    set name Kueche..
    exit
    create heiz_page
    set page_id 4
    set parent_id 2
    set next_id 0
    set prev_id 0
    set name Wohnen
    set heiz_id 10
    exit
    create heiz_page
    set page_id 5
    set parent_id 3
    set next_id 0
    set prev_id 0
    set name Kueche
    set heiz_id 11
    exit

Diese Konfiguration erzeugt folgenden Menu-Baum:

    screensaver_page(1)
    | 
    | 
    +-- dir_page Wohnen..(2)
    |   |
    |   |
    |   +-- heiz_page Wohnen(4)
    |                        
    +-- dir_page Kueche..(3)
        | 
        +-- heiz_page Kueche(5)

Die spezielle ID 0 stellt quasi einen Null-Pointer dar, und wird z.B. fuer
Ende oder Anfang einer Page-Liste (siehe die Pages 2 und 3) verwendet. Ebenso
hat die screensaver_page (1) kein Parent, daher wird hier auch die 0 verwendet.

Uebrigens: Bei den Konfigurationen der Bedienfelder hilft [mkuserpanelconf](mkuserpanelconf).

# Schaltpläne

![hcan-bedienpanel-interface-v01-layout](https://user-images.githubusercontent.com/4243148/45916951-b9578200-be6e-11e8-82ce-d02d86965d1c.png)
[HCAN-Bedienpanel-Interface-v01-partlist.txt](https://github.com/hcanIngo/openHCAN/files/2407739/HCAN-Bedienpanel-Interface-v01-partlist.txt)
![hcan-bedienpanel-v01-layout](https://user-images.githubusercontent.com/4243148/45916952-b9578200-be6e-11e8-807a-ee0fc660f312.png)

![userpanel-v01-seite1](https://user-images.githubusercontent.com/4243148/45916957-bb214580-be6e-11e8-96e2-344a217ad417.png)
![userpanel-v01-seite2](https://user-images.githubusercontent.com/4243148/45916958-bb214580-be6e-11e8-9f9d-1d1349cf8720.png)
**Achtung im Schaltplan ist ein Fehler, C6 und C7 sollten vertauscht sein. Siehe auch Datenblatt vom LM2574.**
![userpanel-v01-seite3](https://user-images.githubusercontent.com/4243148/45916959-bbb9dc00-be6e-11e8-9517-b481078c4112.png)

[eagle-bedienpanel-v01.zip](https://github.com/hcanIngo/openHCAN/files/2407751/eagle-bedienpanel-v01.zip)

[HCAN-Bedienpanel-v01-partlist.txt](https://github.com/hcanIngo/openHCAN/files/2407740/HCAN-Bedienpanel-v01-partlist.txt)

## Statusanzeige auf der Screensaverpage (Hauptseite mit Datum und Uhrzeit)

- Lampen:  
  z.B. "L3" drei Lampen sind aktiv

- Sonstige:  
  z.B. "S2" zwei Sonstige sind aktiv

- Mute:  
  z.B. "P1" ein Passiv-Zustand liegt vor

- Fenster:  
  z.B. "F4" vier Fenster sind offen

- Heizungen:  
  z.B. "H8" die Solltemperatur betraegt fuer acht Heizungen > 15°C  
  z.B. "h6" die Solltemperatur betraegt fuer sechs Heizungen > 0°C (Frostschutz)  
  z.B. keine Anzeige mit "h" oder "H", dann sind alle Heizungen aus  