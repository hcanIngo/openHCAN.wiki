### Idee / Wunsch / Plan

* MQTT TLS/SSL-Sicherung
* Konfigurationskontrolle (z.B. grafisch)
* Autokonfiguration
* telican Autovervollständigung auch im nicht Control Modus
    * z.B. create pow<tab> = create powerport und show ra<tab> = show ram-usage
* Device um eine saubes PWM Signal zu erzeugen.
    * mit dem PCA9685 (16 Kanal I²C Porterweiterung)
    * verwendbar fuer z.B.:
        * Tasterbeleuchtung (und deren Dimmung)
        * Lüfter (z.B. im Schaltschrank)
        * Ansteuerung externer Dimmer (Eltako LUD12)
* Rollläden, Heizungen und Powerports per Taster/Multitaster auf eine bestimmte Einstellung bringen
    * Einen oder meherere Rollländen auf x% bringen
    * Heizung auf AUTO oder Thermostat Modus für x Minuten/Stunden
    * Powerport für x Minuten/Stunden einschalten (WECKER_SET senden)