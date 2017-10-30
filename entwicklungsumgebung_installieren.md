# Entwicklungsumgebung installieren (angewendet @ Ubuntu 17.04 - 64 Bit)

#### Aktuelle HCAN-Quellen holen und die Buildumgebung installieren

*  sudo apt-get install git
*  git clone https://github.com/hcanIngo/openHCAN.git
*  sudo apt-get install pkg-config indent xalan g++ libboost-dev libboost-program-options-dev libboost-regex-dev libreadline-gplv2-dev libxml++2.6-dev
*  sudo apt-get install gcc-avr avr-libc avrdude avarice gdb-avr
*  sudo apt install yui-compressor zip

#### Alles compilieren und installieren

*  cd openHCAN
*  make