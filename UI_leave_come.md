# Userpanel "Leave and Come"-Page

In der Hauptseite des Bedienpanels gelangen wir mit drücken der Ok-Taste zur "Leave and Come"-Page.

Diese entscheidet anhand des [Heizungszustandes] (UI_State_Konfiguration), ob wir das Haus verlassen wollen "Leave" oder zuhause ankommen "Come". Beim Verlassen wird angeboten alle Heizungen auf Frostschutz zu stellen und alle Lampen und Sonstige ausschalten. 

Im Sommer sind die Heizungen in der Regel ausgeschaltet. Sind alle Heizungen aus, dann wird "Leave" oder "Come" aus den eingeschalteten Lampen und Sonstigen abgeleitet.  

Ermittelt das System mit erreichen der "Leave and Come"-Page: 
- "Leave"
  - Erfolgt die LCD-Anzeige:  "Verbraucher abschalten?"
  - Ein Ok-Tasten-Druck führt zum Abschalten aller Verbraucher, die in der [UI-State-Konfiguration] (UI_State_Konfiguration) eingetragen sind und nicht als ignore-Gruppe. 

- "Come"
  - Erfolgt die LCD-Anzeige:  "Automatik-Modus fuer Heizungen?"
  - Ein Ok-Tasten-Druck führt zum Aktivieren der Automatik aller Heizungen, die in der [UI-State-Konfiguration] (UI_State_Konfiguration) eingetragen sind

# EDS Konfiguration 

    create leave_come_page
    set page_id 2
    set parent_id 1
    set next_id 4
    set prev_id 0
    set ignore0 13 	# AB Lampe
    set ignore1 255
    set ignore2 255
    set ignore3 255
    exit