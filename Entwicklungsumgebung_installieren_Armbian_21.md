# Entwicklungsumgebung installieren


## Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

### Armbian 21.08 (Bananapi)
* Vorbereitung siehe hier: openHCAN/pi/Armbian_vorbereiten.txt. Der User tt fuehrt die folgenden Schritte aus.
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-dev libxml++2.6-dev clang sshpass gcc-avr avr-libc avrdude avarice gdb-avr libxml2 libjson-c-dev

## Alles compilieren und installieren

*  cd openHCAN
*  make
*  ./pi/Systemd/installBpi.sh  ->  alles