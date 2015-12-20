Realisierung eines Helligkeitssensors am C1612-Controllerboard. Es werden zyklisch HCAN_HES_HELLIGKEITS_INFO -Nachrichten auf den CAN-Bus gesendet. Eine mögliche Verwendung ist im Zusammenspiel mit dem RolladenAutomat (siehe [C1612rolladenAutomat](C1612rolladenAutomat)). Das Device rolladenAutomat wertet die HCAN_HES_HELLIGKEITS_INFO -Nachrichten aus. In der unten gezeigten EDS-Beispielkonfiguration wird die HCAN_HES_HELLIGKEITS_INFO -Nachricht alle 5 Minuten verschickt (sendCycleMins = 5).

__Hardware__:
Ein Spannungsteiler aus einen SFH300 (www.reichelt.de: SFH 300-3/4) und 47kOhm Widerstand wird an einem der AD Ports (IN8-IN15) am C1612-Board angeschlossen: SFH300-Emitter an Masse und den Kollektor an den AD Port. 47kOhm Widerstand an +5V und an den AD Port.
{{:patch:phototransistorsfh300anschluss.png}}
Der NPN-Fototransistor SFH 300-3/4 hat nur Emitter und Kollektor herausgeführt. Der kürzere Bauteilanschluss ist der Kollektor.
Spektraler Bereich der Fotoempfindlichkeit: 450 ... 1100 nm




# EDS Konfiguration

    create helligkeitssensor
    set port 13
    set gruppe 253
    set feature 0
    set sendCycleMins 5
    exit