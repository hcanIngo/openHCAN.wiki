Powerports werden unter Verwendung der helligkeits_gruppe und einem [helligkeitssensor](helligkeitssensor) unter einer gewissen Helligkeit eingeschaltet. 


# EDS Konfiguration

__Helligkeitssensor verwenden (helligkeits_gruppe = Gruppe des Helligkeitssensors):__
Wird die konfigurierte Helligkeit unterschritten, so wird der Powerport eingeschaltet.

__Automatik per Schalter de-/aktivieren:__
Unter automatikEin_schalter_gruppe kann die Gruppe eines [schalter](schalter)-Devices eingetragen werden, falls die Powerport-Automatikfunktion mit diesem Schalter deaktivierbar sein soll.

__Ausloeser:__
Unter steller_gruppe wird die Gruppe eines [schalter](schalter)-Devices eingetragen werden, mit dem der Powerport gesteuert werden soll. In der Regel ein Tuerschalter.

    ceate powerportAutomat
    set powerport_gruppe 115 #Licht
    set steller_gruppe 144 #Tuerschalter
    set automatikEin_schalter_gruppe 255
    set feature 0
    set helligkeits_gruppe 112 #Helligkeitssensor draussen
    set helligkeitsschwelle 60 #Helligkeitssensor-Wert
    set helligkeitswertueberschreitung 0
    exit
