# Panasonic-Bewegungsmelder im Fingerhutformat

Der Bewegungsmelder meldet die Erkennung eines Objekts. Da das Verhalten des PIR-Sensors mehr einem Schalter entspricht wurde das Device schalter an die Bedürfnisse für diesen Bewegungsmelder angepasst. Für eine sinnvolle Anwendung sollte im zugehörige powerport der Nachlauf aktiviert werden.

Wird noch ein powerportAutomat zwischengeschaltet gelingt eine helligkeitsabhängige Schaltung. Außerdem ist dann optional per Schalter eine Deaktivierung des powerports möglich (mute). 

Datenblatt:
[504928-da-01-de-PIR_BEWEGUNGSSENS_WEISS_5M_AMN31112J.pdf](https://github.com/hcanIngo/openHCAN/files/67897/504928-da-01-de-PIR_BEWEGUNGSSENS_WEISS_5M_AMN31112J.pdf)

# EDS Konfiguration
    create schalter
    set port 67
    set feature 1	# invertiert
    set gruppe 110
    exit