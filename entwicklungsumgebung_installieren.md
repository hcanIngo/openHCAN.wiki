# Entwicklungsumgebung installieren


## Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

### Ubuntu 18.04 - 64 Bit  -ODER-  Armbian 5.34 (Bananapi)
*  sudo apt-get install git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-gplv2-dev libxml++2.6-dev clang sshpass
*  sudo apt-get install gcc-avr avr-libc avrdude avarice gdb-avr

### Unter Arch-Linux würde aus "sudo apt-get install" jeweils "sudo pacman -S"

## Alles compilieren und installieren

*  cd openHCAN
*  make