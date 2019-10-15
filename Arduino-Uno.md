La carte Arduino Uno est une carte à microcontrôleur construite autour de l'ATmega328 ( [fiche technique](http://www.atmel.com/Images/doc8161.pdf) ). Elle possède 14 broches d'entrée/sortie numériques (dont 6 peuvent servir de sorties MLI, ou PWM), 6 entrées analogiques, un oscillateur à quartz de 16 MHz, un connecteur USB, un jack d'alimentation, une embase ICSP, et un bouton d'initialisation (reset). La carte Uno contient tout ce qui est nécessaire au fonctionnement du microcontrôleur. Pour l'utiliser, il suffit de la relier à un ordinateur avec un câble USB, ou encore de l'alimenter à l'aide d'un bloc secteur externe ou de piles.

Contrairement aux cartes de fabrication antérieure, la carte Uno n'utilise pas de puce FTDI pour la conversion USB-série. Cette puce est remplacée sur la carte Uno par un ATmega16U2 (ATmega8U2 jusqu'à la révision 2 de la carte) programmé pour servir de convertisseur USB-série.

La révision 2 de la carte Uno est équipée d'une résistance qui force la ligne HWB du 8U2 au niveau bas et facilite ainsi l'activation du [mode DFU](https://www.arduino.cc/en/Hacking/DFUProgramming8U2).

*Source: https://www.elektor.fr/arduino-uno-r3*