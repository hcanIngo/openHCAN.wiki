Es können Powerports zu gewünschter Zeit automatisch ein- oder ausgeschaltet werden.

Oder Powerports werden unter Verwendung der helligkeits_gruppe und dem Patch [helligkeitssensor](helligkeitssensor) bei gewünschter Helligkeit innerhalb eines Zeitfensters geschaltet. 


# EDS Konfiguration

__Helligkeitssensor verwenden (helligkeits_gruppe = Gruppe des Helligkeitssensors):__
Wird innerhalb des Zeitzonen-Zeitfensters die konfigurierte Helligkeit über- bzw. unterschritten, so wird der Powerport geschaltet.

__Ohne Helligkeitssensor (helligkeits_gruppe = 255):__
Der Powerport wird bei Übereinstimmung mit einer der konfigurierten Zeitzonen geschaltet.

__Automatik per Schalter de-/aktivieren:__
Unter automatikEin_schalter_gruppe kann die Gruppe eines [schalter](schalter)-Devices eingetragen werden, falls die Powerport-Automatikfunktion mit diesem Schalter deaktivierbar sein soll.

    ceate powerportAutomat
    set powerport_gruppe 115 #Licht
    set steller_gruppe 144 #Tuerschalter
    set automatikEin_schalter_gruppe 255
    set feature 0
    set helligkeits_gruppe 112 #Helligkeitssensor draussen
    set helligkeitsschwelle 60 #Helligkeitssensor-Wert
    set helligkeitswertueberschreitung 0
    exit
