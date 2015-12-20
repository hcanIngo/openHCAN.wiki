# Multitaster

Mit dem Multitaster können bis zu zehn unterschiedliche Tast-Events mit nur 1-2 Tastern realisiert werden. D.h. der Taster veränderte seine Funktion. 
Der Multitaster sendet, wenn der Taster (taster_port) gedrückt werden, je nach Stellung der Potis (welches in der poti_gruppe definiert ist) mit einer seiner Gruppen (gruppe0 .. gruppe9). Die Skaleneinteilung ergibt sich aus den konfigurierten Gruppen (d.h. gruppen, die != 255 sind). Das multitaster-Device benötigt HCAN_HES_POTI_POS_CHANGED-Nachrichten und setzt daher auf dem poti-Device auf [poti](poti).

Der Multitaster kann überall wie ein [Device](Device) [taster](taster) verwendet werden und wird ebenfalls über Feature-Bits konfiguriert.


**__Multitaster-Feature Bits (Aktivierung durch Setzen):__**
Bit 0: 	Anstelle der normalen Entprellzeit von 30msec wird eine Entprellzeit von einer Sekunde verwendet.
Bit 1: 	Konfiguration als Rollladentaster auf.
Bit 2: 	Konfiguration als Rollladentaster ab.

![multitasteralsrollladentaster](https://cloud.githubusercontent.com/assets/4243148/11919440/4ed16eda-a753-11e5-9538-abd42c6b9e62.jpg)

__Abbildung:__ Am Drehgeber (Poti) wird die Funktion des oberhalb liegenden Rollladenserienschalters eingestellt. 

# EDS Konfiguration

    create poti
      set port 15
      set gruppe 79
      set feature 0
    exit
    
    create multitaster
    set poti_gruppe 79
    set taster_port 20
    set feature 2  #Rolladentaster AUF
    set gruppe0 80 #Fenster neben Tuer
    set gruppe1 84 #linkes der Westfensterreihe 2
    set gruppe2 88 #mittleres der Westfensterreihe 3
    set gruppe3 86 #rechtes der Westfensterreihe 4
    set gruppe4 82 #Tuer
    set gruppe5 78 #Westfensterreihe 2-4
    set gruppe6 77 #alle
    set gruppe7 255
    set gruppe8 255
    set gruppe9 255
    exit
    
    create multitaster
    set poti_gruppe 79
    set taster_port 21
    set feature 4  #Rolladentaster AB
    set gruppe0 80 #Fenster neben Tuer
    set gruppe1 84 #linkes der Westfensterreihe 2
    set gruppe2 88 #mittleres der Westfensterreihe 3
    set gruppe3 86 #rechtes der Westfensterreihe 4
    set gruppe4 82 #Tuer
    set gruppe5 78 #Westfensterreihe 2-4
    set gruppe6 77 #alle
    set gruppe7 255
    set gruppe8 255
    set gruppe9 255
    exit