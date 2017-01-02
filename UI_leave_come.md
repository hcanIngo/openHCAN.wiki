# Userpanel "Leave and Come"-Page

In der Hauptseite des Bedienpanels gelangen wir mit drücken der Ok-Taste zur "Leave and Come"-Page.
Diese entscheidet anhand des [Heizungszustandes] (UI_State_Konfiguration) und eingeschalteter Lampen und Sonstigen, ob wir das Haus verlassen wollen (Leave) oder zuhause ankommen (Come). Daher Heizungen auf Frostschutz, Lampen und Sonstige ausschalten. 

Hinweis: 
Come hängt aktuell daran, ob alle Heizungen auf Frostschutz stehen. Diese Abfrage ist zum einen nach ca. 11h hinfällig und für den Sommer sicherlich ungeeignet und wird ggf. in einer späteren Version entsprechend angepasst. 

Ermittelt das System mit erreichen der "Leave and Come"-Page: 
- Leave 
  - Erfolgt die LCD-Anzeige:  "Verbraucher abschalten?"
  - Ein Ok-Tasten-Druck führt zum Abschalten aller Verbraucher, die in der [UI-State-Konfiguration] (UI_State_Konfiguration) eingetragen sind und nicht als ignore-Gruppe. 

- Come 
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