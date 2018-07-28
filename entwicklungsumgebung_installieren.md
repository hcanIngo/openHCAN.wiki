# Entwicklungsumgebung installieren


## Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

### Ubuntu 17.04 - 32 Bit
### Ubuntu 18.04 - 64 Bit _(erfolgreicher Test auf Compilierbarkeit)_
### Armbian 5.34 (Bananapi)

*  sudo apt-get install git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-gplv2-dev libxml++2.6-dev clang sshpass
*  sudo apt-get install gcc-avr avr-libc avrdude avarice gdb-avr


### Manjaro Linux 17.1 - 64 Bit _(Einstieg, falls jemand openHcan auf ein Arch-Linux bringen moechte!)_
*  sudo pacman -S git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo pacman -S pkg-config indent xalan-c gcc boost-libs readline libxml++2.6 clang sshpass
*  sudo pacman -S avr-gcc avr-libc avrdude avrdude avr-gdb


## Alles compilieren und installieren

*  cd openHCAN
*  make