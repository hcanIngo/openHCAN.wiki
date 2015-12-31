# Rolladen: Befehls-Reaktionstabelle

Position des Rolladens wird im Folgenden mit Pos abgekürzt. 

|               | Zustand: unten gestoppt | Zustand: oben gestoppt | Zustand: mittig gestoppt | Zustand: faehrt abwaerts | Zustand: faehrt aufwaerts   |
| --------      | ------------   | ----          | --------        | ---             | ---                |
| **Befehl**                                                                                              |
| SollPos = 100 (auf)   | auffahren      | -             | auffahren       | anhalten        | anhalten           |
| SollPos = 0 (zu) | -              | zufahren      | zufahren        | anhalten        | anhalten           |
| SollPos = x          | fahre zur Pos  | fahre zur Pos | fahre zur Pos   | anhalten        | anhalten           |
| STOP          | -              | -             | -               | anhalten        | anhalten           |

## Reaktionen im Detail

* zufahren:  
  * SollPos = 0, **Dir-Relais = 1**   --- 0,5 s --->   **Power-Relais = 1**

* auffahren: 
  * SollPos = 100, **Power-Relais = 1**

* fahre zur Pos: 
  * SollPos > IstPos, **Power-Relais = 1**
  * SollPos < IstPos, **Dir-Relais = 1**   --- 0,5 s --->   **Power-Relais = 1**
  * SollPos = IstPos, keine Reaktion (-)

* anhalten: 
  * abwaertsfahrt: **Dir-Relais = 0**   --- 0,5 s --->   **Power-Relais = 0**
  * aufwaertsfahrt: **Power-Relais = 0**

Hinweis: Während der 0,5 s Wartezeit (blockingtimer) wird jeder weitere Befehl abgeblockt. 
Die Wartezeit, bevor das Power-Relais angesprochen werden darf, ist immer dann notwendig, wenn sich der Zustand des Dir-Relais aendern soll.

## Laufzeittimer 
Der Laufzeittimer dient dem automatischen Anhalten des Rolladenantriebes. 

**Power-Relais = 1** führt zum Starten des Laufzeittimers und mit 
**Power-Relais = 0** wird der Laufzeittimer wieder gestoppt.

Der Laufzeittimerwert [s] entspricht jeweils einer IstPos [%]. Die IstPos [%s] wird sekuendlich mit der SollPos [%] verglichen. Gleichheit fuehrt zum Anhalten.  