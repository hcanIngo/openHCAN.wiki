# Das Device rolladenSchlitzpos ermöglicht die folgende Funktionalität:
Ist ein Rollladen geschlossen und wird dann ein Fenster geöffnet, so wird der Rollladen zum Lüften in Schlitzposition gefahren.
Mit Schließen des Fensters wird der Rollladen automatisch wieder geschlossen.

__Ein RolladenSchlitzpos-Objekt managt die Schlitzpositionsaufträge, wenn:__
- ein Fensterreedkontakt einem Rollladen zugeordnet ist  oder
- zwei Einzelfensterreedkontakte einem Rollladen zugeordnet sind.

# EDS Konfiguration

    create reedkontakt
    set port 65
    set gruppe 4
    set modus 1
    set feature 0
    exit

    create rolladenSchlitzpos
    set reed0 4		
    set reed1 255
    set rolladen 9
    exit

    create rolladen
    set port_power 24
    set port_dir 25
    set taster 9
    set feature 0
    set laufzeit 120
    set max_rekalib 12000
    set gruppe0 255
    set gruppe1 52
    set gruppe2 255
    set gruppe3 255
    exit