# Entwicklungsumgebung installieren


## Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

### Armbian 21.08 (Bananapi)
* Vorbereitung siehe hier: openHCAN/pi/Armbian_vorbereiten.txt und openHCAN/pi/Systemd/Makefile
*  sudo apt-get install git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-dev libxml++2.6-dev clang sshpass
*  sudo apt-get install gcc-avr avr-libc avrdude avarice gdb-avr

## Alles compilieren und installieren

*  cd openHCAN
*  make
*  Falls der Bananapi eingerichtet werden soll hilft: openHCAN/pi/Systemd/installBpi.sh