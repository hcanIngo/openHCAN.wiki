# hcand - HCAN Daemon

hcand ist die zentrale Frame-Verteilerstelle im PC. Alle HCAN Teilnehmer im PC
bzw. im Netzwerk (z.B. [telican](telican)) senden und empfangen Frames von hcand.

*Hinweis*: hcand ist nur fuer die Frame-Verteilung innerhalb des PCs bzw. des
Netzwerkes zustaenig. Der Frameaustausch mit dem CAN Bus findet ueber den
[hcanhid](hcanhid) statt, welcher mit dem Hostinterface spricht. Auch hat er nichts
mit der CAN Bus Kommunikation zu tun.
