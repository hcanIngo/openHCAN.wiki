# Userpanel Statusanzeige

In der Hauptseite des Bedienpanels können Zustände wie 
- Aktive Kindersicherungen (P)
- Aktive Heizungen (H)
- Geöffnete Fenster (F)
- Eingeschaltete Lampen (L)
- Eingeschaltete Sonstige (S)
angezeigt werden. 
 
# EDS Konfiguration

Aktive Kindersicherungen (P = Passiv, daher Kindersicherung aktiv; P3 = drei Kindersicherungen aktiv).  
Es erfolgt keine Anzeige, wenn alles aktiv ist, daher keine Kindersicherung zur Passivitaet führt. 

    create userpanel_mute
    set mute0 110 	# EG 
    set mute1 255
    set mute2 255
    set mute3 255
    set mute4 255
    set mute5 255
    set mute6 255
    set mute7 255
    set mute8 255
    set mute9 255
    set mute10 255
    set mute11 255
    set mute12 255
    set mute13 255
    set mute14 255
    set mute15 255
    set mute16 255
    set mute17 255
    set mute18 255
    set mute19 255
    set mute20 255
    set mute21 255
    set mute22 255
    set mute23 255
    exit
    
Aktive Heizungen / Solltemperatur (H = Heizungen > 15°C, h = Heizungen > 0°C).
Es erfolgt keine Anzeige, wenn alle Heizungen aus sind (alle 0°C melden).  
    
    create userpanel_heizungen
    set heizung0 112 	# EG Flur
    set heizung1 255    # z.B. Kindersicherung im Kinderzimmer 1
    set heizung2 255    # z.B. Kindersicherung im Kinderzimmer 2
    set heizung3 255
    set heizung4 255
    set heizung5 255
    set heizung6 255
    set heizung7 255
    set heizung8 255
    set heizung9 255
    set heizung10 255
    set heizung11 255
    set heizung12 255
    set heizung13 255
    set heizung14 255
    set heizung15 255
    set heizung16 255
    set heizung17 255
    set heizung18 255
    set heizung19 255
    set heizung20 255
    set heizung21 255
    set heizung22 255
    set heizung23 255
    exit
    
Geöffnete Fenster (F = Fenster; F2 = zwei offene Fenster).
    
    create userpanel_reedkontakte
    set reed0 24 		# S-Tuer OG
    set reed1 255
    set reed2 255
    set reed3 255
    set reed4 255
    set reed5 255
    set reed6 255
    set reed7 255 
    set reed8 255
    set reed9 255
    set reed10 255
    set reed11 255
    set reed12 255
    set reed13 255
    set reed14 255
    set reed15 255
    set reed16 255
    set reed17 255
    set reed18 255
    set reed19 255
    set reed20 255
    set reed21 255
    set reed22 255 
    set reed23 255
    exit
    
Eingeschaltete Lampen (L = Lampe; L4 = vier eingeschaltete Lampen).
    
    create userpanel_lampen
    set lampe0 36		# OG S-Decke
    set lampe1 255
    set lampe2 255
    set lampe3 255
    set lampe4 255
    set lampe5 255
    set lampe6 255
    set lampe7 255
    set lampe8 255 
    set lampe9 255
    set lampe10 255
    set lampe11 255
    set lampe12 255
    set lampe13 255
    set lampe14 255
    set lampe15 255
    set lampe16 255
    set lampe17 255
    set lampe18 255
    set lampe19 255
    set lampe20 255
    set lampe21 255
    set lampe22 255
    set lampe23 255
    exit
    
Eingeschaltete Sonstige (S = Sonstiges; S1 = ein eingeschaltetes Sonstiges Betriebmittel).
    
    create userpanel_sonstige
    set sonstiges0 107	# Musik-Anlage
    set sonstiges1 255
    set sonstiges2 255
    set sonstiges3 255
    set sonstiges4 255
    set sonstiges5 255
    set sonstiges6 255
    set sonstiges7 255 	
    set sonstiges8 255 	 
    set sonstiges9 255 	 
    set sonstiges10 255 	  
    set sonstiges11 255 	  
    set sonstiges12 255	
    set sonstiges13 255	
    set sonstiges14 255	
    set sonstiges15 255	
    set sonstiges16 255	
    set sonstiges17 255	
    set sonstiges18 255	
    set sonstiges19 255	
    set sonstiges20 255	
    set sonstiges21 255	
    set sonstiges22 255	
    set sonstiges23 255
    exit