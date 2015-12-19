# IO-Erweiterung für ein C1612-Controllerboard

Verwendete Hardware: MCP23017-E/SP, 16 Bit I/O-Port-Expander mit I2C Schnittstelle

##### Es gibt zwei Board-Typen:

A: IO-Exp32-Board mit zwei MCP23017 und somit 32 Aus- oder Eingaben
B: IN-Exp64-Board mit vier MCP23017 und somit 64 Eingaben

Ein I2C-Strang hat maximal 8 MCP23017-IC's (= 16 MCP23017-Ports).

##### Die Boards können als Eingaben oder Ausgaben konfiguriert werden:

- MCP23017-IC's mit den Adressen 0,1,2,3 werden als Ausgaben initialisiert.
- MCP23017-IC's mit den Adressen 4,5,6,7 werden als Eingaben initialisiert.

##### Ausgänge:

- Mit A: IO-Exp32-Board durch A2=0, A1=0 (0: switch ON) -> Adressen 0,1
- Mit A: IO-Exp32-Board  durch A2=0, A1=1 (0: switch ON) -> Adressen 2,3

##### Eingänge:

- Mit B: IN-Exp64-Board durch A2=1 (Jumper nicht gesteckt) -> Adressen 4,5,6,7
- Mit A: IO-Exp32-Board durch A2=1, A1=0 (0: switch ON) -> Adressen 4,5
- Mit A: IO-Exp32-Board durch A2=1, A1=1 (0: switch ON) -> Adressen 6,7

### A: IN/OUT-Erweiterung für den Hutschienengehäuseboden (Erweiterung um 32 Ein-/Ausgänge)

Hier der Schaltplan: [io-expander32_eeprom_final_int.pdf](https://github.com/hcanIngo/openHCAN/files/67562/io-expander32_eeprom_final_int.pdf)

TODO Beschreibung

### B: IN-Erweiterung für den Hutschienengehäusedeckel (Erweiterung um 64-Eingänge)

Hier der Schaltplan: [io-expander64-4-osv.pdf](https://github.com/hcanIngo/openHCAN/files/67563/io-expander64-4-osv.pdf)

![in-erweiterung_64eingaenge](https://cloud.githubusercontent.com/assets/4243148/11914686/d667709c-a686-11e5-9ab1-53657a607243.jpg)

Pinbelegung/Index-Belegung (Port-Index 16 ... 79). Die MCP23017-IC's liegen unter der Wannensteckerstiftleiste (Ausrichtung der Platine wie im Bild): 

    | --- Adr 7, Port B --- |  | --- Adr 6, Port B --- |  | --- Adr 5, Port B --- |  | --- Adr 4, Port B --- | 
    | --------------------- |  | --------------------- |  | --------------------- |  | --------------------- | 
      +-----------------------------------------------------------------------------------------------------+
    | 79 78 77 76 75 74 73 72 71 70 69 68 67 66 65 64    47 46 45 44 43 42 41 40 39 38 37 36 35 34 33 32 | 1
    | -------------------------------------------------------------------------------------------------- | -
    | 63 62 61 60 59 58 57 56 55 54 53 52 51 50 49 48    31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 | 2
      +-----------------------------------------------------------------------------------------------------+
    | --- Adr 7, Port A --- |  | --- Adr 6, Port A --- |  | --- Adr 5, Port A --- |  | --- Adr 4, Port A --- | 
    | --------------------- |  | --------------------- |  | --------------------- |  | --------------------- | 
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-   
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-
            ->A-IC4-B`<-	    ->`A-IC3-B`<-		  ->`A-IC2-B`<-		    ->`A-IC1-B<-



      |--- Adr 7, Port B ---| |--- Adr 6, Port B ---|    |--- Adr 5, Port B ---| |--- Adr 4, Port B ---|
    +-----------------------------------------------------------------------------------------------------+
    | 79 78 77 76 75 74 73 72 71 70 69 68 67 66 65 64    47 46 45 44 43 42 41 40 39 38 37 36 35 34 33 32  | 1 
    | 63 62 61 60 59 58 57 56 55 54 53 52 51 50 49 48    31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16  | 2 
    +-----------------------------------------------------------------------------------------------------+
      |--- Adr 7, Port A ---| |--- Adr 6, Port A ---|    |--- Adr 5, Port A ---| |--- Adr 4, Port A ---|
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-   
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-
          ->A-IC4-B<-		    ->A-IC3-B<-		       ->A-IC2-B<-	       ->A-IC1-B<-

Sollte ein MCP23017-IC mit der Initialisierung beim Systemstart des C1612-Controllers als nicht erreichbar gemeldet werden, so kann mit der obigen Adressbelegung das ggf. defekte IC gezielt ausgetauscht werden.


###  Beschreibung der Konfiguration des ports-Devices

TODO
