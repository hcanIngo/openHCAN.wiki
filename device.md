# Device

Als *Device* wird bei HCAN alles bezeichnet, was ein physisches Objekt in der Realitaet repraesentiert oder auch nur ein logisches Objekt darstellt.

Jedes Device hat ein EDS Objekt, welches die persistenten Daten enthaelt.
Jedes [Board](board) kann mehrere Devices beherrbergen.

Folgende Devices existieren:

* [taster](taster)                 sendet Frames, wenn ein angeschlossener Taster gedrueckt wird     
* [powerport](powerport)           schaltet einen 230V Verbraucher ueber ein externes Relais/SSR
* [powerportAutomat](powerportAutomat) Powerports nach Zeit oder nach Helligkeit (innerhalb eines Zeitfensters) ein- oder ausschalten. Optional per Schalter deaktivierbar.
* [heizung](heizung)               steuert ein Heizkoerperventil                                     
* [lichtzone](lichtzone)           komplexere Gruppensteuerung aenlich einem Treppenhausautomaten    
* [reedkontakt](reedkontakt)       ueberwacht einen Kontakt, typischerweise ein Reed-Kontakt         
* [rolladen](rolladen)             steuert einen Rolladen ueber zwei externe Relais
* [rolladenAutomat](rolladenAutomat) Rollläden zu gewünschter Zeit automatisch in eine beliebige Position bringen
* [rolladenSchlitzpos](rolladenSchlitzpos) Geschlossene Rollläden automatisch in Lüften-/Schlitz-Position fahren, wenn ein zugehöriges Fenster geöffnet wird
* [tempsensor](tempsensor)         liest Temperaturen aus DS1820 Temperatursensoren                  
* [timeservice](timeservice)       Zeitdienst                                                                    
* [zeitschaltuhr](zeitschaltuhr)   schaltet einen [powerport](powerport) zu gewissen Zeiten                       
* [zeitzone](zeitzone)             bildet einen Zeitbereich mit Wochen- und Tageszeit ab                         
* [dunstabzugport](dunstabzugport) steuert einen Dunstabzug in Abhaengigkeit von offenen Fenstern/Tueren         
* [ports](C1612-IO-Erweiterung) Erweitert digitale Ein- und Ausgänge kostengünstig und platzsparend (am C1612-Board)
* [helligkeitssensor](helligkeitssensor) Sendet Helligkeitssensornachrichten auf den CAN-Bus
* [bewegungsmelder](bewegungsmelder)
* [multitaster](multitaster) Taster der abhängig von der Stellung des Poti-Drehgebers die entsprechend konfigurierten Funktionen ausführt
* [poti](poti) Realisierung eines Drehgebers durch Auswertung der Position eines Potentiometers (z.B. zur Dimmersteuerung oder Multitasterwahl)
* [schalter](schalter) Schalter statt Taster. Anwendungsbeispiele: 
  * Türschalter, 
  * Unterputzbewegungsmelder [Pollin-Bewegungsmelder](Pollin-Bewegungsmelder) oder [Mini-Panasonic-Bewegungsmelder](Mini-Panasonic-Bewegungsmelder). 
  * Zusätzlich ist es möglich den Schalter erst unterhalb einer konfigurierten Helligkeitsschwelle in Betrieb zu nehmen (z.B. um die Beleuchtung per Türschalter für eine Speisekammer mit Außenfenster automatisch zu steuern).
* [zentralheizungspumpe](zentralheizungspumpe) Ansteuerung einer Umwälzpumpe im Heizkreis von Zentralheizungen
* [dcf77](dcf77) Ermöglicht den Anschluss eines DCF77-Moduls am Controllerboard

* [uigesheizpage](uigesheizpage) Userpanel gesamt_heiz_page zur komfortableren gleichzeitigen Bedienung mehrerer Heizungen
* [uipulsgeber](uipulsgeber) Userpanel mit Drehimpulsgeber für die Tasten UP/DOWN und OK (Nur einspielen wenn die entsprechende Hardware verwendet wird!)

Weitere Devices und oder Device-Erweiterungen befinden sich hier: [Patches](patch/index)