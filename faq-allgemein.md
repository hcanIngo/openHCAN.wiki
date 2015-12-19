# Allgemeine FAQ

**Q: Braucht man dazu Linux oder laeuft das auch unter Windows ?**

Zur Zeit laufen die PC-basierten Tools ([telican](telican),[hcand](hcand),[hcanhid](hcanhid)) nur
unter Linux.  Ich persoenlich nutze kein Windows, daher hat ein Port fuer mich
keine Prioritaet.  Da HCAN Opensource ist, ist es jedem freigestellt, die Tools
nach Windows (oder einem anderen OS) zu portieren.

Wenn Du ein aktuelles Debian System einsetzt, so kannst Du die Debian Pakete
verwenden und musst die hcan-tools nicht selbst compilieren.

**Q: Ist HCAN denn auch fuer Linux-Anfaenger geeignet?**

Fuer blutige Anfaenger auf keinen Fall! Du solltest Linux-Grundlagen mitbringen,
d.h. der Umgang mit der Shell, den Entwicklungs-Tools fuer make und gcc sollte
man beherrschen.

*Ich kann und werde keinen kostenlosen Support fuer Linux-Anfaenger leisten!*

**Q: Ich komme eher aus der Software-Ecke, spreche fliessend C/C++. Ist HCAN
denn auch fuer Elektronik-Anfaenger geeignet?**

Wenn Du nicht 2 linke Haende hast, dann sollte der Nachbau der Schaltungen auf
gefertigten Platinen kein Problem sein - ein bischen Loetuebung ist aber noetig,
vor allem der SMD IC FT245 auf dem Hostinterface-v02 ist fuer Anfaenger nicht
ganz einfach.

**Q: Ich arbeite bisher nur mit Windows, und habe auch noch keine Erfahrung
mit den Atmega's von Atmel. Kann ich HCAN trotzdem zum Laufen bringen?**

Du solltest mit einfachen Projekten beginnen - am besten unter Linux kleine
Atmega-Steuerungen realisieren. Wenn Du Dich dann sicher fuehlst, und bei
Problemen weisst, wo Du hinfassen musst, so ist ein Einstieg in HCAN kein
grosses Problem!

**Q: Warum gibt es keine Dimmer, keine IR-Fernbedienung, keine Pizzaofen-
Anbindung und auch keinen HCAN-MP3-Wecker?**

Weil ich HCAN in meiner Freizeit entwickle und diese auch nur begrenzt ist! Das
eine oder andere koennte in den naechsten Jahren sicher dazukommen!

HCAN ist Opensource, feel free :-)

**Q: Warum gibt es noch keine GUI?**

Siehe vorige Frage; Du kannst aber gerne eine GUI mit Deinem persoenlichen
Vorlieben in Deiner Lieblingssprache unter Deinem Lieblings-OS selbst schreiben:
die HCAN Frames werden auf dem PC ueber UDP/IP uebertragen; jede aktuelle
Sprachumgebung sollte Netzwerkprogrammierung ermoeglichen.

Wie es genau funktioniert: HCAN ist Opensource, feel free :-)

**Q: Muss denn ein Linux Server laufen, damit der Hausbus funktioniert ?**

Nein, es wird kein Server zum reinen Betrieb benoetigt. Die Module sind
Bus-Master, d.h. sie senden und emfpangen selbststaendig, vergleichbar mit
einem Netzwerk von PCs.

Allerdings wird ein Rechner oder Server zur Konfiguration, Wartung etc.
benoetigt. Er muss aber nicht die ganze Zeit laufen.

Einziges Problem: Da der Hausbus auf eine genaue Zeit/Datums-Referenz
angewiesen ist, und diese Funktion normalerweise der Time-Daemon (//telican
--timed//) erledigt, sollte man noch einen Zeitgeber bauen und an den Bus
anschliessen, sofern man keinen Server durchlaufen lassen moechte.

Die Controller, die die Backup-Time-Services anbieten, verlieren bei
Stromabschaltung ihre Zeit.

**Q: Braucht man die USV ?**

Die Controller halten die Konfiguration im EEPROM. Nur der aktuelle Zustand
(welches Licht ist an, ist der Rolladen nun oben oder unten?) halten sie im
RAM. Diesen Stand verlieren sie bei Stromausfall.

Das verhindert die USV.

**Q: Welchen Kabeltyp sollte man verwenden?**

Ich persoenlich verwende Y(ST)Y 10x2x0.6 und 4x2x0.6; die Aderpaare verwende
ich sowohl fuer den CAN Bus als auch fuer andere Niederspannungsanwendungen wie
24V Versorgung fuer kleine Verbraucher wie z.B. Bedienfelder. Auch sind Taster,
Temperatursensoren (1Wire), Reedkontakte, Heizungssteller, Sprechanlage etc. 
darueber angeschlossen.

Dabei stoert sich in der Praxis nichts gegenseitig. Man kann natuerlich auch
CAT5 o.ae. verwenden, was aber nicht noetig ist.

Achtung bei 24V- oder anderen Stromversorgungen: der 0.6er Querschnitt ist
nicht fuer hohe Stroeme sinnvoll, da sonst zu viel Spannungsabfall und damit
Leistung auf der Strecke bleibt! Zwischen den Schaltschraenken habe ich fuer
die 24V Stromversorgung 4x1.5mm^2, also effektiv 2x3mm^2 verwendet.

**Q: Welche Topologie sollte man verwenden?**

CAN ist, soweit mir bekannt, nur fuer reinen Linienbetrieb mit kleinen
Abzweigungen spezifiziert. Daher habe ich einen durchgehenden Strang verwendet
- allerdings fahre ich alle CAN Devices sternfoermig an und verwende dabei ein
Aderpaar fuer den Hin- und eines fuer den Rueckweg. Somit laesst sich trotz
Einstrang-Forderung eine sternfoermige Verkabelung realisieren. Beide Enden
des Strangs (er ist ingsesamt rund 350-400m lang) sind mit 120 Ohm
Widerstaenden terminiert (maximale Laenge bei CAN mit 125KHz: ca. 500m).

Es gibt auch Leute, die von einer funktionierenden sternfoermigen Verkabelung
berichten - im PCA82C250 AppNote Dokument finden sich dazu auch Details,
wie dann terminiert werden muss. Damit habe ich allerdings keine Erfahrung.

**Q: Wie stabil ist denn HCAN?**

HCAN kann als stabil bezeichnet werden - die Installation laeuft
jetzt (200902) seit dem Einzug vor fast 2 Jahren sehr zuverlaessig.

**Q: Wie ausfallsicher ist HCAN?**

Jedes Modul ist Busmaster und voellig autonom lauffaehig. Sollte als ein Modul
ausfallen, so sind nur die Funktionen, die von diesem Modul bereitgestellt
werden, gestoert. Im Gegensatz zu einem PC gibt es (ausser moeglicherweise
mechanischen Relais) keine bewegten Teile - auch muss man ja nicht das billigste
Netzteil fuer die 24V Versorgung verwenden.

**Q: Wie benutzerfreundlich ist HCAN von der Bedienung her?**

Das Licht wird weiterhin per Taster gesteuert, ebenso die Rollaenden. Nur die
Heizkoerper sind nicht mehr direkt per Hand verstellbar (sofern man auch die
Heizkoerper per HCAN steuert). Die Menue-Struktur der Bedienfelder sollte in
Zeiten von Handys und DVD-Playern kein grosses Problem darstellen - oft
benoetigte Funktionen sind per F1-F4 schnell zu erreichen.

Allerdings muss zwischen Bedienung und Konfiguration unterschieden werden!

**Q: Ich bin mir nicht sicher, ob ich HCAN wirklich in meiner Wohnung / meinem
Haus einsetzen soll.**

Vorteil: Du bist Herstellerunabhaengig, alles ist Opensource, Du kannst Deine
Vorlieben realisieren.

Nachteil: Du musst, da Du Dein eigener Support bist, alles soweit im Griff
haben, dass der Haussegen nicht schief haengt. Du musst selbst Ersatzteile
einlagern etc.

Wenn Du bereit bist, eine eigene Loesung zu bauen und Du Dir den initialen
Entwicklungsaufwand sparen moechtest, dann ist HCAN das Richte!

Wenn Du billig zu einer Hausautomatisierung kommen willst, Dir der ganze
Aufwand zu viel ist und Du hoffst, billiger als z.B. KNX/EIB wegzukommen,
solltest Du diese weitreichende Entscheidung nochmal ueberdenken!

**ACHTUNG: 

Ich kann und werde selbstverstaendlich keinerlei Haftung uebernehmen. Wenn Dein
Haus dunkel ist, ist es Dein persoenliches Problem, das Du persoenlich zu
verantworten hast!**

Auszug aus dem GPL-Disclaimer:

    HCAN is distributed in the hope that it will be useful, but WITHOUT
    ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
    FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License
    for more details.

**Q: Gibt es ein Starterkit? Kann man gefertigte Platinen beziehen?**

Ja. Siehe [Bezugsquellen](bezugsquellen)
