# Ziele


*  Guenstiger als z.B. EIB
    * die Arbeitszeit wird nicht gerechnet
    * keine Kosten fuer Aprobationen wie EMV, CE etc
    * keine Kosten fuer einen Vertriebs- und Schulungsaparat

*  Lange wartbar, flexibel erweiterbar
    * Standard-basiert (CAN)
    * Offener Source-Code
    * ausfuehrliche Dokumentation ;-)
    * Ersatzteillager kann selbst eingerichtet werden

*  Robust und ausfallsicher
    * ohne Kostendruck werden die Bauteile nicht am Rand ihrer Leitungsfaehigkeit gefahren
    * Bus ist eine passive Leitung, somit geringes Ausfallsrisiko
    * CAN sorgt fuer Fehlererkennung, erneute Uebertragung etc.
    * USV Betrieb fuer viele Stunden autonomen Busbetrieb aus Autobatterien
    * Ueberspannungsschutz durch Varistoren; macht natuerlich nur im Kombination mit einem Ueberspannungsschutz in der Hauselektrik Sinn
    * PC und Bus durch das Hostinterface galvanisch getrennt ueber Optokoppler

# Features

Eine HCAN-Installation der Version 2.0 ermoeglicht folgendes:

## Schalten von Licht und Steckdosen


*  einfache Schaltung per Taster

*  Gruppenschaltung per Taster

*  Treppenhaus-Automatik (Timer) Schaltung

*  Virtuelle Taster ueber Bedienfelder

## Steuern von Rollaeden


*  Steuern von Rollaeden ueber Taster und Bedienfelder

*  bisher zeitliche Steuerung z.B. ueber PC

## Regelung von Raumtemperaturen


*  Steuern von Heizkoerperventilen ueber Stellglieder (z.B. Heimeier EMO-TEC 24V)

*  Regeln von Raumtemperaturen im Automatik, Thermostat- und "Manuell"-Modus

*  Einstellen des Modus und der Parameter ueber die Bedienfelder

*  automatisches Erkennen von offenden Fenstern ueber Reedkontakte; Ventil wird geschlossen

## Informationen ueber die Bedienfelder


*  Zimmertemperaturen

*  Aussentemperatur

*  Abfrage von offenen Fenstern

## PC Tools


*  Loggen von HCAN Frames auf dem Bus

*  Flexible Abfragen, um z.B. Temperatur-Graphiken zu erstellen

# Nachteile


*  Pflege und Wartung in Eigenverantwortung

*  komplexes System birgt mehr Risiken als eine klassische Elektrik
