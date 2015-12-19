# hcanaddressd - HCAN Address Daemon

Das hcanaddressd weisst HCAN Teilnehmern (z.B. [telican](telican)) dynamisch eine
[Adresse](hcan-address) zu. Das Prinzip ist wie bei DHCP im Netzwerk: Ein
Knoten fragt seinen DHCP Server und bekommt eine IP-Adresse; HCAN Teilnehmer
fragen hcanaddressd und bekommen eine [HCAN Adresse](hcan-address) zugeteilt.

Die Kommunikation erfolgt im Gegensatz zu der Frame-Kommunikation zwischen
[hcand](hcand) und den anderen Teilnehmern nicht per UDP, sondern per TCP: Der
anfordernde Teilnehmer oeffnet eine TCP Verbindung zum hcanaddressd; nach
dem Zustandekommen der Verbindung schreibt der hcanaddressd sofort eine
freie HCAN Adresse in den Verbindungskanal und markiert sie als *verwendet*.
Der Teilnehmer haelt die Verbindung so lange offen, bis er die Adresse nicht
mehr benoetigt. Nach dem Abbau der Verbindung markiert hcanaddressd die
Adresse wieder als *frei*.

