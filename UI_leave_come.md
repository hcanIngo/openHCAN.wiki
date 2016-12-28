# Userpanel "Leave and Come"-Page

In der Hauptseite des Bedienpanels gelangen wir mit drücken der Ok-Taste zur "Leave and Come"-Page.
Diese entscheidet anhand des [Heizungszustandes] (UI_State_Konfiguration), ob wir das Haus verlassen wollen (Leave) oder zuhause ankommen (Come). 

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