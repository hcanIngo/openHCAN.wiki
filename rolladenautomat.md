Es können Rollläden zu gewünschter Zeit automatisch ab- oder aufgefahren, bzw. in eine beliebige Position gebracht werden (z.B. in eine Sonnenschutzposition).

Oder Rollläden werden unter Verwendung der helligkeits_gruppe und dem Patch [helligkeitssensor](helligkeitssensor) bei gewünschter Helligkeit innerhalb eines Zeitfensters verfahren. Dazu sendet innerhalb dieses Zeitfensters das Device rolladenAutomat einmalig ein HCAN_HES_ROLLADEN_POSITION_SET. Erst nach Verlassen und Wiedereintritt in die Zeitzone kann ein HCAN_HES_ROLLADEN_POSITION_SET abermals gesendet werden. Somit kann der Bewohner des Hauses auch innerhalb der Zeitzone die Rollläden in eine andere Position bringen, als der in rolladen_soll_position vorgegebenen. 



# EDS Konfiguration

__Helligkeitssensor verwenden (helligkeits_gruppe = Gruppe des Helligkeitssensors):__
Wird innerhalb des Zeitzonen-Zeitfensters die konfigurierte Helligkeit über- bzw. unterschritten, so wird der Rollladen verfahren.

- helligkeitswertueberschreitung = 1 (Rollladen soll geöffnet werden, wenn es hell wird):
Reaktion auf Überschreitung der Helligkeitsschwelle.

- helligkeitswertueberschreitung = 0 (Rollladen soll geschlossen werden, wenn es dunkel wird):
Reaktion auf Unterschreitung der Helligkeitsschwelle.

__Ohne Helligkeitssensor (helligkeits_gruppe = 255):__
Der Rollladen wird bei Übereinstimmung mit einer der konfigurierten Zeitzonen verfahren.

__Automatik per Schalter de-/aktivieren:__
Unter automatikEin_schalter_gruppe kann die Gruppe eines [C1612schalter](C1612schalter)-Devices eingetragen, falls die Rolladen-Automatikfunktion per Schalter deaktivierbar sein soll. 

    create rolladenAutomat
    set rolladen_gruppe 52 #alle Rolllaeden im OG
    set rolladen_soll_position 100 #Rollladen soll geoeffnet werden
    set automatikEin_schalter_gruppe 13
    set feature 0
    set zeitzone0_id 8
    set zeitzone1_id 27
    set helligkeits_gruppe 112 #Helligkeitssensor
    set helligkeitsschwelle 80 #Helligkeitssensor-Wert
    set helligkeitswertueberschreitung 1 #Reaktion bei Ueberschreitung der Helligkeitsschwelle
    exit  
    
und zum zeitgesteuerten Schließen der Rolläden:

    create rolladenAutomat
    set rolladen_gruppe 52 #alle Rolllaeden im OG
    set rolladen_soll_position 0 #Rollladen soll geschlossen werden
    set automatikEin_schalter_gruppe 13
    set feature 0
    set zeitzone0_id 8
    set zeitzone1_id 27
    set helligkeits_gruppe 112 #Helligkeitssensor
    set helligkeitsschwelle 80 #Helligkeitssensor-Wert
    set helligkeitswertueberschreitung 1 #Reaktion bei Ueberschreitung der Helligkeitsschwelle
    exit
