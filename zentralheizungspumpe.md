Das Device zentralheizungspumpe dient der Ansteuerung einer Umwälzpumpe im Heizkreis von Zentralheizungen. Die Heizungen ([Device](Device) [heizung](heizung)) senden ihren Wärmebedarf (HEIZUNG_WAERMEBEDARF_INFO Frames), anhand dessen die Zentralheizungspumpe geschaltet wird. 

Das Device Zentralheizungspumpe sendet den Befehl zum ein- oder ausschalten an ein Device Powerport, das den Schaltvorgang durchführt. 

# EDS Konfiguration

    create zentralheizungspumpe
    set port 255  # ungenutzt
    set feature 0
    set gruppe 106
    exit
