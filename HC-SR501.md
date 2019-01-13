# Bewegungsmelder HC-SR501

[Google Suche](https://www.google.de/search?q=HC-SR501)

# Vorbereitung

Man muss den Bewegungsmelder (speziell wenn man mehrere parallel schalten will) mit einer Hilfsschaltung anschließen.  
![](https://user-images.githubusercontent.com/24392133/51067308-4470a980-1611-11e9-9729-917f89844dc1.png)

Laesst sich recht einfach auf einem Stueck Streifenraster aufbauen:
![](https://user-images.githubusercontent.com/24392133/51067397-2eafb400-1612-11e9-8aa7-1ba9e68fd174.png)

Da der Bewegungsmelder sonst (anders als ein Taster) "High Active" ist, bleibt ohne dieses Hilfsschaltung, nur die Möglichkeit ihn als Schalter zubetreiben: [siehe Panasonic Bewegungsmelder](Mini-Panasonic-Bewegungsmelder)

# Anschluss und Einstellung

Links die Buchenleiste für den direkten Anschluss an den Bewegungsmelder.  
Rechts der Anschluss an das Board.  
Will man mehrere Bewegungungsmelder parallel anschliessen, bekommt jeder Bewegungungsmelder die obige Schaltung verpasst, dann kann man alle "Data" Pins auf einen Input legen.  
Der oder die Bewegungungsmelder werden auf minimale Zeit eingestellt (Datenblatt!)  

# Devices

Man benoetigt eine [Powerport](powerport) und einen/mehrere [Taster](taster)  
Der Powerport bekommt das Feature 12 (Bit 2 + 3 gesetzt) und der Timer wird nach belieben eingestellt.  
Das bewirkt dass sofortige Einschalten bei der ersten Bewegung mit verzoegertem Ausschalten (Wert von timer).  
Jede weitere Bewegung setzt den internen Timer wieder zurueck.  
Das Licht geht x Sekunden/Minuten nach der letzen Bewegung aus.  
Und man kann diese Zeit bequem per Config anpassen ohne den Melder ausbauen zu müssen.  

# EDS Konfiguration
    create powerport
    set port 2
    set feature 12
    set gruppe0 130
    set gruppe1 255
    set gruppe2 255
    set timer 1
    set mute 255
    exit

    create taster
    set port 1
    set feature 0
    set gruppe 130
    exit
