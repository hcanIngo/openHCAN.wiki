# Bewegungsmelder HC-SR501

[Google Suche](https://www.google.de/search?q=HC-SR501)

# Vorbereitung

Man sollte den Bewegungsmelder (speziell wenn man mehrere parallel schalten will) mit einer Hilfsschaltung anschließen.
![](https://user-images.githubusercontent.com/24392133/51067308-4470a980-1611-11e9-9729-917f89844dc1.png)

Laesst sich recht einfach auf einem Stueck Streifenraster aufbauen:
![](https://user-images.githubusercontent.com/24392133/51067397-2eafb400-1612-11e9-8aa7-1ba9e68fd174.png)

# Anschluss und Einstellung

Links die Buchenleiste für den direkten Anschluss an den Bewegungsmelder.  
Rechts der Anschluss an das Board.  
Der oder die Bewegungungsmelder werden auf minimale Zeit eingestellt (Datenblatt!)  

# Devices

Man benoetigt eine [Powerport](powerport) und einen/mehrere [Taster](taster)  
Der Powerport bekommt das Feature 12 (Bit 2 + 3 gesetzt)  und Timer nach belieben  
Das bewirkt das das sofortige einschalten bei der ersten Bewegung mit verzoegertem ausschalten (set timer x)   
Jede weitere Bewegung setzt den internen Timer wieder zurueck.  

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
