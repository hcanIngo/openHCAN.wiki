# Controller-1612-smd

Hardwareerneuerung des [Controller-1612](Controller_1612) auf Basis von SMD Komponenten.
Alle Anschlußparameter können hier nachgelesen werden.

![c1612-front](https://cloud.githubusercontent.com/assets/4243148/11914669/d5d11ee4-a686-11e5-8403-b87802dbb3c1.jpeg)

![c1612-back](https://cloud.githubusercontent.com/assets/4243148/11914668/d5c140b4-a686-11e5-8aca-c8dc99cf45a7.jpeg)

# Unterschiede zum Controller-1612

Die Unterscheide zum Original sind 8MHz Takt sowie Interrupt Anschluß vom MCP2515. 
Einen Vorteil durch den Interrupt ist so direkt nicht bemerkbar. Die Timerfrequenz ist dann statt 3,6kHz nur noch 200Hz. 
Der fehlende PD2 ist durch den TX1RTS des MCP2515 kompensiert. Hier fehlt nur die Output Funktionalität, aber dann kann man halt keinen 1Wire oder Portextender an dem Pin I14 betreiben.
Das Layout ist so gestaltet, dass die Leiterplatte bis an die Pfostenleisten abgesägt werden kann und das Ganze dann direkt auf eine Erweiterungskarte gesteckt werden kann. Das passt dann auch in die 2. Etage des C4 Hutschienengehäuses. In der 1. Etage können dann direkt Relais verbaut werden.
