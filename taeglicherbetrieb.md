# HCAN im taeglichen Betrieb

Im Folgenden sind ein paar Dinge um HCAN beschrieben, die den taeglichen
Betrieb umfassen.

# Daemons

_Hinweis: Die Daemons auf dem PC sind nicht wirklich betriebsrelevant - sie sind nur fuer die Administration und fuer "Spielereien" vom PC aus relevant. Der Bus mit den Boards selbst ist autonom und unabhaengig._

Sofern man einen Server 24x7 laufen hat, bietet sich es sich an, die
verschiedenen HCAN Daemons ueber automatisch starten und ueberwachen zu lassen.  
Hier muss man unterscheiden ob die Linux Distrubution mit dem alten "init" oder mit dem neueren "systemd" arbeitet.
Am einfachsten geht das mit dem Befehl `pstree`:

    root@bananapi:~# pstree
    init─┬─apache2───6*[apache2]

oder  

    root@bananapi2:~# pstree
    systemd─┬─NetworkManager───2*[{NetworkManager}]

### Bei systemd geht man so vor:
[Daemons unter systemd einrichten und starten](hcan-und-systemd)


### Bei init geht man so vor:  
So sieht eine Beispiel-Konfiguration in /etc/inittab aus:

    HC1:2345:respawn:/usr/sbin/hcand
    HC2:2345:respawn:/usr/sbin/hcanaddressd
    HC3:2345:respawn:/usr/sbin/hcanhid -d /dev/ttyUSB0
    HC5:2345:respawn:/usr/bin/telican --timed
    HC8:2345:respawn:/usr/sbin/hcanswd --archive-mode --user hcandata --dir /var/hcan/hdump 
    
Nach Reload der Konfiguration (durch *init q*) startet der Init-Prozess
die angegebenen Daemons. Wenn einer davon abstuerzt, so startet er ihn neu.
Wenn das allerdings in kurzer Zeit mehrfach passiert (z.B. weil ein
Grund vorliegt, der den Start verhindert), gibt er nach mehreren Versuchen
auf und meldet in *var/log/daemons* oder *var/log/messages*:

    init: Id "HC3" respawning too fast: disabled for 5 minutes

In diesem Falle laesst sich [hcanhid](hcanhid) nicht starten, was ueblicherweise am
fehlenden /dev/ttyUSB0 liegt. Damit man solche und andere (hoffentlich
seltenen) Probleme mitbekommt, empfehle ich [check_hcan](check_hcan) in Verbindung mit
Nagios [http://www.nagios.org](http://www.nagios.org). Nagios kann so konfiguriert werden, dass er
E-Mails oder SMS bei Problemen versendet.

Auf der Seite [hcanhid-udev](hcanhid-udev) ist beschrieben, wie man das udev System passend konfiguriert,
so dass das Hostinterface immer unter einem festen Device-Namen erscheint. Dann sieht
der Eintrag in *etc/inittab* so aus:

    HC3:2345:respawn:/usr/sbin/hcanhid -d /dev/hcan-hi0

Damit lassen sich nun auch mehrere Hostinterfaces betreiben. Beispielsweise
habe ich ein Hostinterface fuer den produktiven Betrieb und eines, welches am
Entwicklungs-CAN-Bus angeschlossen ist.

Siehe [hcanhid mit udev](hcanhid-udev).

# Config Backups

Damit man immer aktuelle Backups von den Board-Konfigurationen hat, empfiehlt
es sich, einen Cronjob einzurichten:

    # Output der Cronjobs senden an:
    MAILTO=mah@localhost
    
    # Jeden Sonntag um Mitternacht ein Config Backup:
    0 0 * * 7   /home/mah/bin/backup-house

Das Script */home/mah/bin/backup-house* sieht dann so aus:

    #!/bin/bash
    
    set -e 
    
    cd /pfad/zum/backup/verzeichnis
    
    for i in `seq 401 413` 450 451 452 453; do
          echo "Backup von $i..."
          hcan-backup-config $i
          echo
    done 

Man bekommt dann bei jedem Lauf des Script den Output und kann ueberpruefen, ob
das Backup auch ohne Fehler durchgelaufen ist. Ein Ausdruck der Konfigurationen
empfiehlt sich von selbst.

Uebrigens: Bei den Konfigurationen der Bedienfelder hilft [mkuserpanelconf](mkuserpanelconf).
