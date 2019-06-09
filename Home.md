Start date: 2018-06-23

Goal: Design and produce a Linux-based handheld gamestation.

## Roadmap
**Set up**
- [ ] Create the folder structure.
- [x] Choose e-cad software. Eagle
- [X] Create the e-cad project.
- [ ] Choose development environment.
- [ ] Create the software project.

**Identify critical components**
- [X] Choose microcontroller.
[OSD3358-512M-BSM ](https://www.mouser.se/ProductDetail/?qs=EU6FO9ffTwcMv%252bJ9U2q9dQ%3d%3d)
- [X] Choose LCD. [Midas MCT050TC12W800480LML](http://se.farnell.com/midas/mct050tc12w800480lml/display-lcd-tft-5-800x480-landscape/dp/2664764?ost=2664764&aka_re=1&ddkey=http%3Ase-SE%2FElement14_Sweden%2Fsearch) [(FPC-connector)](http://se.farnell.com/amp-te-connectivity/4-1734592-0/connector-ffc-fpc-0-5mm-40way/dp/1816399?ost=1816399&ddkey=http%3Ase-SE%2FElement14_Sweden%2Fsearch)
- [X] Choose LCD backlight driver [MIC2287CYD5](https://se.farnell.com/microchip/mic2287cyd5-tr/pwm-wled-driver-1-2mhz-sot23-5/dp/2509928)
- [X] Choose controller method. PSP-like. Tactile buttons + [joystick](https://www.mouser.se/ProductDetail/Adafruit/3103?qs=sGAEpiMZZMu3xu3GWjvQiNYGelyCK9VRtps0yT1eiSg%3d) [(FPC-connector)](http://se.farnell.com/amphenol-icc-fci/sfv4r-1ste9hlf/fpc-ffc-0-5mm-r-a-bottom-4way/dp/1888036?st=fpc)
- [X] Choose battery. 2x cylindrical lithium batteries. [Battery holders](https://www.mouser.se/ProductDetail/Keystone-Electronics/1044?qs=sGAEpiMZZMt13fpse6CWDcsKo9dIUAB%2ftYjYxKFWHA0iIWePbsxxYg%3d%3d)
- [X] Choose power controller. Not needed as the OSD3358 has an internal Li-Ion battery circuit.
- [X] Choose audio. [Speaker](http://se.farnell.com/pro-signal/abs-233-rc/speaker-0-5w-7khz-8-ohm/dp/2759912) using [i2s codec](http://www.ti.com/lit/ds/symlink/tlv320aic3100.pdf) with integrated mono amplifier. [3-pole 3mm jack](https://se.farnell.com/lumberg/1501-04/socket-2-5mm-jack-chassis/dp/1216977?st=audio%20connector%20pcb) 
   Alternativ CODEC: [TLV320DA](https://www.mouser.se/ProductDetail/Texas-Instruments/TLV320DAC3100IRHBR?qs=sGAEpiMZZMv%252BLKsN4bqzynzACfjvYyzt9tsERCT02ZM%3D)
- [X] Choose memory method.
SD-Card ([push-pull](http://se.farnell.com/molex/47309-2651/connector-micro-sd-header-smt/dp/1568092), [bar](http://se.farnell.com/molex/504528-0892/micro-sd-card-8pos-smt/dp/2524057) or [push-push](http://se.farnell.com/te-connectivity/2174803-2/micro-sim-conn-push-pull-6pos/dp/2778491)) + [Flash Memory](https://www.mouser.se/ProductDetail/Toshiba-Memory/TH58NVG4S0HTA20?qs=sGAEpiMZZMsIA2dzklOPM6KM7QbR4pvuNcNd%252bzCrvaT3xmSaeWDYkQ%3d%3d)

**Schematic design**
- [ ] Design the MCU circuit.
     - [X] Make MCU symbol/footprint.
     - [ ] Design boot circuit.
- [ ] Design the power circuit.
     - [X] Understand MCU power circuit.
     - [ ] Design clamping circuit between VDDSHV and SYS_VDD.
     - [ ] Design battery footprints.
- [ ] Design connectors.
     - [ ] Make USB connector symbol/footprint.
     - [ ] Make audio connector symbol/footprint.
     - [ ] Design USB ESD protection.
     - [ ] Design audio ESD protection.
     - [ ] Design SD card ESD protection.
     - [ ] Chassis ESD shielding.
- [ ] Design the display circuit.
     - [ ] Make LED driver symbol/footprint.
     - [ ] Make LCD symbol/footprint.
     - [ ] Design LED driver circuit.
     - [ ] Design LCD circuit.
- [ ] Design the controller circuit.
     - [ ] Make button symbol/footprint.
     - [ ] Make joystick symbol/footprint.
     - [ ] Design button circuit.
     - [ ] Design joystick circuit.
- [ ] Design the audio circuit.
     - [ ] Make DAC symbol/footprint.
     - [ ] Make amplifier symbol/footprint.
     - [ ] Make speaker symbol/footprint. [JST PH 2.0mm](https://se.farnell.com/jst-japan-solderless-terminals/b2b-ph-sm4-tb-lf-sn/connector-header-smt-2mm-2way/dp/9492534?st=JST%20PH%202.0mm) connector.
     - [ ] Design amplifier circuit.
     - [ ] Design audio circuit. 

- [ ] Design the memory circuit.
     - [ ] Make SD-card holder symbol/footprint.
     - [ ] Make flash symbol/footprint.
     - [ ] Design memory circuit.

**PCB Design**

**Software**