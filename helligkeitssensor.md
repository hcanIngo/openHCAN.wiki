Realisierung eines Helligkeitssensors am C1612-Controllerboard. Es werden zyklisch HCAN_HES_HELLIGKEITS_INFO -Nachrichten auf den CAN-Bus gesendet. Eine mögliche Verwendung ist im Zusammenspiel mit dem RolladenAutomat (siehe [rolladenAutomat](rolladenAutomat)). Das Device rolladenAutomat wertet die HCAN_HES_HELLIGKEITS_INFO -Nachrichten aus. In der unten gezeigten EDS-Beispielkonfiguration wird die HCAN_HES_HELLIGKEITS_INFO -Nachricht alle 5 Minuten verschickt (sendCycleMins = 5).

__Hardware__:
Ein Spannungsteiler aus einen SFH300 (www.reichelt.de: SFH 300-3/4) und 47kOhm Widerstand wird an einem der AD Ports (IN8-IN15) am C1612-Board angeschlossen: SFH300-Emitter an Masse und den Kollektor an den AD Port. 47kOhm Widerstand an +5V und an den AD Port.

![phototransistorsfh300anschluss](https://cloud.githubusercontent.com/assets/4243148/11919413/64d22248-a752-11e5-83b5-96e3f26488d0.png)

Der NPN-Fototransistor SFH 300-3/4 hat nur Emitter und Kollektor herausgeführt. Der kürzere Bauteilanschluss ist der Kollektor.
Spektraler Bereich der Fotoempfindlichkeit: 450 ... 1100 nm  

Der angegebene Spannungsteiler eignet sich um den Helligkeitssensor zentral draussen anzubringen.
Moechte man den individuellen Helligekeitswert in einem Raum messen, muss man den Spannungsteiler anders aufteilen. Infos folgen ...

Datenblatt: [SFH300_Datasheet.pdf](https://github.com/hcanIngo/openHCAN/files/67910/SFH300_Datasheet.pdf)

# EDS Konfiguration

    create helligkeitssensor
    set port 13
    set gruppe 253
    set feature 0
    set sendCycleMins 5
    exit