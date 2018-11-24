# hcan Dienste als Daemons mit systemd

## start Script
folgende Datei anlegen z.B. im homedir:

    nano /home/USER/startHcanDienste.sh
mit z.B. diesem Inhalt:

    #!/bin/sh
    echo Starte die HCAN-Dienste
    /usr/sbin/hcand &
    /usr/sbin/hcanaddressd &
    /usr/sbin/hcansocketd &
    /usr/bin/telican --timed &
    /usr/sbin/hcan4mqttpc &
Dienste die man nicht braucht, kann man mit # auskommentieren

Ausfuehrbar machen:

    chmod u+x /home/USER/startHcanDienste.sh

## systemd Konfiguration
folgende Datei anlegen. Der Name "hcan" kann frei gewählt werden:

    nano /etc/systemd/system/hcan.service

mit diesem Inhalt ("USER" durch den Benutzernamen ersetzen):

    [Unit]
    Description=OpenHCAN: Homeautomation CAN (Systemd)

    [Service]
    Type=forking
    GuessMainPID=yes
    ExecStart=/home/USER/startHcanDienste.sh
    User=USER
    WorkingDirectory=/home/USER

    [Install]
    WantedBy=multi-user.target

Danach die systemd Konfiguration neu laden:

    systemctl daemon-reload

Und den Dienst "einschalten". Dadurch wird der Dienst beim Systemstart automatisch gestartet

    systemctl enable hcan.service

Jetzt können die Dienste so gesteuert werden:  
Starten:

    systemctl start hcan.service

Status:

    systemctl status hcan.service

sieht dann z.B. so aus:

    ● hcan.service - OpenHCAN: Homeautomation CAN (Systemd)
       Loaded: loaded (/etc/systemd/system/hcan.service; enabled; vendor preset: enabled)
       Active: active (running) since Sat 2018-11-24 16:21:18 CET; 8min ago
        Tasks: 3 (limit: 2055)
       CGroup: /system.slice/hcan.service
               ├─8700 /usr/sbin/hcand
               ├─8701 /usr/sbin/hcanaddressd
               └─8702 /usr/sbin/hcansocketd

    Nov 24 16:21:18 bananapi systemd[1]: Starting OpenHCAN: Homeautomation CAN (Systemd)..
    Nov 24 16:21:18 bananapi startHcanDienste.sh[8699]: Starte die HCAN-Dienste
    Nov 24 16:21:18 bananapi systemd[1]: Started OpenHCAN: Homeautomation CAN (Systemd).
    Nov 24 16:21:18 bananapi startHcanDienste.sh[8699]: hcanaddressd[8701]: hcanaddressd
    Nov 24 16:21:18 bananapi hcanaddressd[8701]: hcanaddressd started.
    Nov 24 16:21:18 bananapi startHcanDienste.sh[8699]: hcand[8700]: hcand started.
    Nov 24 16:21:18 bananapi hcand[8700]: hcand started.

Stop:

    systemctl stop hcan.service