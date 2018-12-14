# Poti

Ermöglicht die Realisierung eines Drehgebers durch Auswertung der Position eines Potentiometers (z.B. zur Dimmersteuerung oder Multitasterwahl).

Ein Poti hat drei Kontakte.  
Der Linke kommt an GND und der Rechte an VCC.  
Der Mittelabgriff eines Potis wird an einem der AD Ports (IN8-IN15) eines C1612-Controllerboards angeschlossen.  
Dadurch ergibt sich ein variabler Spannungsteiler.  

Ändert sich die Einstellung des Potis signifikant, wird ein HCAN_HES_POTI_POS_CHANGED gesendet. Eine mögliche Verwendung ist im Zusammenspiel mit dem Multitaster (siehe [multitaster](multitaster)). Mit dem Multitaster können dann viele Tast-Events auch mit nur 1-2 Tastern realisiert werden.

# EDS Konfiguration

    create poti
    set port 15
    set gruppe 79
    set feature 0
    exit