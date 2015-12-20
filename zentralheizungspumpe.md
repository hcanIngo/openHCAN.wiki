Das Device zentralheizungspumpe dient der Ansteuerung einer Umwälzpumpe im Heizkreis von Zentralheizungen. Die Heizungen ([:Device](/Device) [:heizung](/heizung)) senden ihren Wärmebedarf (HEIZUNG_WAERMEBEDARF_INFO Frames), anhand dessen die Zentralheizungspumpe geschaltet wird. 

# EDS Konfiguration

    create zentralheizungspumpe
    set port 11
    set feature 0
    set gruppe 106
    exit
