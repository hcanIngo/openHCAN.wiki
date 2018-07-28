# Entwicklungsumgebung installieren


## Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

### Ubuntu 17.04 - 32 Bit
### Ubuntu 18.04 - 64 Bit (erfolgreicher Test auf Compilierbarkeit)
### Armbian

*  sudo apt-get install git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-gplv2-dev libxml++2.6-dev clang sshpass
*  sudo apt-get install gcc-avr avr-libc avrdude avarice gdb-avr


### Manjaro Linux - 64 Bit
*  sudo pacman -S git
*  sudo pacman -S pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-gplv2-dev libxml++2.6-dev clang sshpass
*  sudo apt-get gcc-avr avr-libc avrdude avarice gdb-avr


## Alles compilieren und installieren

*  cd openHCAN
*  make
