# hcanswd

Der HCAN Storage Writer Daemon ist fuer das Loggen von HCAN Frames zustaendig.
Das Loggen der Frames hilft bei der Fehlersuche, wenn z.B. die Frage auftaucht:
*Seit wann meldet der Reedkontakt denn "offen"? Ah, seit gestern 14:30, da habe ich an den Kabeln gewackelt ;-)*

Der hcanswd legt jeden Tag ein neues Dumpfile in */var/hcan/hdump*/ an; diese
Dumpfiles lassen sich mit [hcandq](hcandq) analysieren.
## Optionen

    $ hcanswd
    hcanswd options:
    -h [ --help ]         shows the available options
    --user arg            user id to run under
    --archive-mode        Archive mode logs to directory 
    -o [ --out ] arg      standard mode: file to store data to
    --dir arg             archive mode: directory to store data to

Im Normalfall wird der hcanswd mit den Optionen

    /usr/sbin/hcanswd --archive-mode --user hcandata --dir /var/hcan/hdump

ausgefuehrt (bzw. vom init Prozess gestartet). Bei einer durchschnittlichen
HCAN Installation im Einfamilienhaus fallen pro Tag etwa 2-4 MB an Logdaten an.
Damit auf Dauer nicht die Platte volllaeuft, sollte man regelmaessig per Hand
(oder per cron) alte Dumpfiles loeschen - das erledigt der noch nicht
automatisch.

