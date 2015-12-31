# Rolladen: Befehls-Reaktionstabelle

|               | Zustand: unten gestoppt | Zustand: oben gestoppt | Zustand: mittig gestoppt | Zustand: faehrt abwaerts | Zustand: faehrt aufwaerts   |
| --------      | ------------   | ----          | --------        | ---             | ---                |
| **Befehl**                                                                                              |
| AUF           | auffahren      | -             | auffahren       | halt            | halt               |
| ZU            | -              | zufahren      | zufahren        | halt            | halt               |
| POS           | fahre zu Pos   | fahre zu Pos  | fahre zu Pos    | halt            | halt               |
| STOP          | -              | -             | -               | halt            | halt               |

# Reaktionen im Detail
* auffahren: SollPos = 100, Dir-Relais = 1  -- 0,5s -->  Power-Relais = 1
* zufahren:  SollPos = 0, Dir-Relais = 0 --0,5s--> Power-Relais = 1
* fahre zu Pos: 
  * SollPos > IstPos, Dir-Relais = 1 --0,5s--> Power-Relais = 1
  * SollPos < IstPos, Dir-Relais = 0 --0,5s--> Power-Relais = 1
* halt: 
  Power-Relais = 1  --0,5s--> Dir-Relais = 0
  