# Userpanel Gesamt-Heiz-Page

Diese zusätzliche Page im Userpanel (UI) ermöglicht die gleichzeitige Bedienung mehrerer Heizungen. Dazu ist im UI ein EDS-Objekt gesamt_heiz_page ergänzt. Die gesamt_heiz_page bietet die folgenden Funktionen:
*  aus
*  Frost. (Frostschutz)
*  Therm. (Thermostat)
*  auto

Es werden die Modi des C1612-EDS-Objektes [heizung](heizung) für alle konfigurierten Heizungen (z.B. für eine gesamte Etage) angesprochen. Die Funktion Frostschutz spricht genauso wie die Funktion Thermostat den C1612-Modus Thermostat an. Der Unterschied zwischen den Funktionen Thermostat und Frostschutz besteht in den Vorgaben für Temperatur und Dauer. 

Folgende Vorgabewerte legt dieser Patch im UI-Quellcode fest:
*  Frost. (Frostschutz): 10°C, 18 Std.
*  Therm. (Thermostat): 18°C, 4 Std.
Diese sind am Bedienpanel (UI) editierbar. Sie dienen nur als Ausgangspunkt der Bedienung.
 
# EDS Konfiguration

    create gesamt_heiz_page
    set page_id 91
    set parent_id 90
    set next_id 0
    set prev_id 0
    set name Heiz EG	#Erdgeschoss
    set heiz_id0 1	#ID Heizung Raum 1
    set heiz_id1 2	#ID Heizung Raum 2
    set heiz_id2 3	#ID Heizung Raum 3
    set heiz_id3 4	#ID Heizung Raum 4
    set heiz_id4 255
    set heiz_id5 255
    set heiz_id6 255
    set heiz_id7 255
    set heiz_id8 255
    set heiz_id9 255
    set heiz_id10 255
    set heiz_id11 255
    exit