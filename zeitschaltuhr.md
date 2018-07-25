# Zeitschaltuhr

Eine Zeitschaltuhr schaltet zu bestimmten Zeiten einen Powerport ein bzw. aus.
Diese Zeiten sind ueber bis zu 8 [Zeitzonen](zeitzone) definierbar.

# EDS Konfiguration

    create zeitschaltuhr
    set power_gruppe 17
    set automatikEin_schalter_gruppe 255
    set zeitzone0_id 160
    set zeitzone1_id 255
    set zeitzone2_id 255
    set zeitzone3_id 255
    set zeitzone4_id 255
    set zeitzone5_id 255
    set zeitzone6_id 255
    set zeitzone7_id 255
    exit
    
    create zeitzone
    set gruppe 160
    set day_pattern 62
    set from_hour 5
    set from_minute 45
    set to_hour 6
    set to_minute 0
    exit

Diese Beispielkonfiguration laesst jeden Werktag von 5:45 bis 6:00 die
Warmwasser-Umwaelzpumpe (angeschlossen an powerport 17) laufen.




    create zeitschaltuhr
    set power_gruppe 6     # Weihnachtsdeko
    set automatikEin_schalter_gruppe 109
    set zeitzone0_id 27
    set zeitzone1_id 255
    set zeitzone2_id 255
    set zeitzone3_id 255
    set zeitzone4_id 255
    set zeitzone5_id 255
    set zeitzone6_id 255
    set zeitzone7_id 255
    exit

Diese Beispielkonfiguration folgt der Zeitzoneneinstellung der zeitzone 27 und kann bei Bedarf ueber den Schalter 109 (automatikEin_schalter_gruppe) de-/aktiviert werden. 

# Regelmaessige Meldungen
Das Device versendet in reglmaessigen Abstaenden seinen aktuellen Status, damit z.B. ein Controller der eben erst gebootet hat den Status nicht erst bei der naechsten Aenderung mitbekommt.  
Das Interval wird ueber die Konstante ZEITSCHALTUHR_UPDATE_INTERVAL definiert und steht aktuell auf ca. 2,8 Minuten.