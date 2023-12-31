# Funktion des Hostinterfaces

Das Hostinterface verbindet den PC ueber USB mit dem HCAN Bus. Es leitet HCAN
Frames transparent in beiden Richtungen weiter - es besitzt keine eigene HCAN
Adresse.

![hostinterface-v02](https://cloud.githubusercontent.com/assets/4243148/11914685/d6633bee-a686-11e5-8ee3-754be2581493.jpg)

# Anschluesse

Die Anschluesse (links, von oben):


*  CAN Bus (Hi,Lo)

*  Spannungsversorgung (24V,GND)

*  USB

![hcan-hi-v02-anschluesse](https://cloud.githubusercontent.com/assets/4243148/11914678/d601d584-a686-11e5-9824-a403b3105dfb.png)

# Firmware

Da hier nicht so haeufig mit Firmware Updates gerechnet wird, wird hier kein
Bootloader verwendet. // Hintergund: Es waere ein spezieller USB-Bootloader
noetig gewesen, dazu dann ein entsprechendes Tool auf Host-Seite. Das ist fuer
die wenigen Updates zu aufwaendig.//

Die Fuses werden, wie auf der [Fuses Seite](fuses) beschreiben, gesetzt.
Die Firmware wird compiliert:

    $ cd firmwares/hostinterface-v02
    $ make clean
    $ make

und geflasht:

    $ make load

Details zur weiteren Inbetriebnahme finden sich [hier](inbetriebnahme).

# hcanhid mit udev

Damit das Hostinterface immer den gleichen Device Namen im */dev* Verzeichnis erhaelt, kann
man das udev-System passend [einrichten](hcanhid-udev).

# Schaltpläne

![hcan-hi-v02-seite-1](https://cloud.githubusercontent.com/assets/4243148/12049710/2bb04a30-aeeb-11e5-9db8-88848b8a9080.png)

![hcan-hi-v02-seite-2](https://cloud.githubusercontent.com/assets/4243148/12049712/2bb1cc48-aeeb-11e5-86f0-3ab019fa640a.png)
**Achtung im Schaltplan ist ein Fehler, C13 und C14 sollten vertauscht sein. Siehe auch Datenblatt vom LM2574.**

[eagle-hi-v02.zip](https://github.com/hcanIngo/openHCAN/files/2407758/eagle-hi-v02.zip)