# v3.0
The BOM for this board is committed to the [repository](https://github.com/bitfieldlabs/afterglow/blob/master/afterglow_pcb_v30/afterglow_bom.csv).

# v2.1 (Whitestar)
The Afterglow S.A.M./Whitestar BOM is [here in the repository](https://github.com/bitfieldlabs/afterglow/blob/master/afterglow_whitestar_pcb_v21/gerber/afterglow_whitestar_cpl_jlc.csv).

# v1.4

|Ref |Quantity |Value |Component |Mouser Link |Reichelt Link |
|-----|---------|-------|-----------|------|------|
|R1-R24 | 24 | 1k | Resistor SMD 805 | |[SMD-0805 1,00K](https://www.reichelt.de/smd-widerstand-0805-1-0-kohm-125-mw-1--smd-0805-1-00k-p32886.html?&nbc=1) |
|R35-R42 | 8 | 2k | Resistor SMD 805 | |[SMD-0805 2,20K](https://www.reichelt.de/smd-widerstand-0805-2-2-kohm-125-mw-1--smd-0805-2-20k-p32890.html?&nbc=1) |
|R43, R45, R47, R49, R51, R53, R55, R57 | 8 | 220 | Resistor SMD 805 | |[SMD-0805 220](https://www.reichelt.de/smd-widerstand-0805-220-ohm-125-mw-1--smd-0805-220-p32878.html?&nbc=1) |
|R25, R27-R34, R44, R46, R48, R50, R52, R54, R56, R58-R66 | 25 | 10k | Resistor SMD 805 | |[RND 0805 1 10K](https://www.reichelt.de/smd-widerstand-0805-10-kohm-125-mw-1--rnd-0805-1-10k-p183251.html?&nbc=1) |
|R26 | 1 | 0.22 | Resistor SMD 2512 | [756-LRMAP2512R20FT4](https://www.mouser.ch/ProductDetail/756-LRMAP2512R20FT4) |[ISA SMS-R220-1](https://www.reichelt.de/smd-widerstand-2512-220-mohm-3-w-1--isa-sms-r220-1-p238436.html?&trstct=pos_0&nbc=1) |
|R67 | 1 | 0 | Zero Ohm Resistor/Wire bridge<br/>Only needs to be populated/closed when using +18V from columns | | |
| C1 | 1 | 1000uF | Capacitor THT | [667-EEU-FS1V102LB](https://www.mouser.ch/ProductDetail/667-EEU-FS1V102LB) |[S-F 1M 35](https://www.reichelt.de/elko-radial-1-000-f-35v-rm5-105-c-10000h-20--s-f-1m-35-p228673.html?&nbc=1) |
|C2, C4 | 2| 0.33uF | Capacitor SMD | [80-C0805C334K3RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C334K3RAUTO) |[KEM X7R0805 330N](https://www.reichelt.de/vielschicht-kerko-330nf-50v-125-c-kem-x7r0805-330n-p207075.html?&nbc=1) |
| C3 | 1 | 0.1uF | Capacitor SMD | [80-C0805C104J5RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C104J5RAUTO) |[KEM X7R0805 100N](https://www.reichelt.de/vielschicht-kerko-100nf-50v-125-c-kem-x7r0805-100n-p207073.html?&nbc=1) |
| D1,D10-D17 | 9 | | Schottky Diode SOD-128-2 | [RB080LAM-30](https://www.mouser.ch/ProductDetail/755-RB080LAM-30TR) |
| D2-D9 | 8 | 4.7V | Zener Diode SOD-323 | [610-CMDZ5230B](https://www.mouser.ch/ProductDetail/610-CMDZ5230B) |[BZX 384-C4V7 NXP](https://www.reichelt.de/zenerdiode-4-7-v-0-3-w-sod-323-bzx-384-c4v7-nxp-p219419.html?&nbc=1) |
| U1, U2 | 2 | | 74HC165 SOIC-16 | [771-74HC165D-T](https://www.mouser.ch/ProductDetail/771-74HC165D-T) |[74HC 165D NXP](https://www.reichelt.de/shift-register-8-bit-2--6-v-so-16-74hc-165d-nxp-p216626.html?&nbc=1) |
| U3 | 1 |  | LM7805 TO-220 | [511-L7805CV](https://www.mouser.ch/ProductDetail/511-L7805CV) |[L 7805 CV](https://www.reichelt.de/spannungsregler-fest-5-v-1-5a-4-to-220-l-7805-cv-p200897.html?&nbc=1) |
| U5, U6 | 2 | | 74HC595 SOIC-16 | [771-74HC595D-T](https://www.mouser.ch/ProductDetail/771-74HC595D-T) |[74HC 595D NXP](https://www.reichelt.de/shift-register-8-bit-2--6-v-so-16-74hc-595d-nxp-p216628.html?&nbc=1) |
| U7 | 1 | | ULN2803A SOIC-18 | [595-ULN2803ADWR](https://www.mouser.ch/ProductDetail/595-ULN2803ADWR) |[ULN 2803 ADW](https://www.reichelt.de/eight-darlington-arrays-soic-18-uln-2803-adw-p189072.html?&trstct=pos_2&nbc=1) |
|Q1-Q8 | 8 | | IRFR9024NTRPBF TO-252-2 | [942-IRFR9024NTRPBF](https://www.mouser.ch/ProductDetail/942-IRFR9024NTRPBF) |[IRFR9024NPBF](https://www.reichelt.de/mosfet-p-ch-55v-11a-0-175r-to252aa-irfr9024npbf-p254777.html?&trstct=pos_0&nbc=1) |
|Q9-Q16 | 8 | | IRLR024NTRPBF TO-252-2 | [942-IRLR024NTRPBF](https://www.mouser.ch/ProductDetail/942-IRLR024NTRPBF) |[IRLR024NPBF](https://www.reichelt.de/mosfet-n-logl-55v-17a-0-065r-to252aa-irlr024npbf-p254823.html?&trstct=pos_0&nbc=1) |
| F1 | 2 | 2A SB | Fuseholder6x32 | [693-0751.0062](https://www.mouser.ch/ProductDetail/693-0751.0062) |Holder: SCH 7510052
Fuse: LITT 0218002.MXP](
| J1,J5,J7 | 3 | | Molex_KK 9 Pins 3.96mm | [538-09-65-2098](https://www.mouser.ch/ProductDetail/538-09-65-2098) |  |
| J2,J4,J6,J8 | 4 | | Molex_KK 9 Pins 2.54mm | [538-22-27-2091](https://www.mouser.ch/ProductDetail/538-22-27-2091) |  |
| J3 | 1 | | Molex_KK-41791-02_02x3.96mm_Straight |  |  |
| J9 | 1 | | Molex_KK-41791-03_03x3.96mm_Straight |  |  |
| SW1 | 1 | | DIP Switch 4 Positions | [710-418117270904](https://www.mouser.ch/ProductDetail/710-418117270904)|[NT 04](https://www.reichelt.de/dip-schalter-liegend-4-polig-nt-04-p13532.html?&nbc=1) |
| A1 | 1 | | Arduino nano | [992-ARD-NANO30NP](https://www.mouser.ch/ProductDetail/992-ARD-NANO30NP) or [Generica](https://www.aliexpress.com/item/Freeshipping-Nano-3-0-controller-compatible-for-arduino-nano-CH340-USB-driver-NO-CABLE/32818544709.html?spm=2114.search0104.3.1.8cfb4bcrAorKM&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10344_10068_10342_10343_10340_10341_10084_10617_10083_10616_10618_10615_10307_10134_10313_10059_10534_100031_10103_441_10624_442_10623_10622_10621_10620_10142,searchweb201603_25,ppcSwitch_2&algo_expid=122825c4-60a0-4b55-8694-d991fdfa0a4d-0&algo_pvid=122825c4-60a0-4b55-8694-d991fdfa0a4d&priceBeautifyAB=1)|[Female Header: BL 1X50G7 2,54](https://www.reichelt.de/buchsenleiste-50-pol-gerade-rm-2-54-h-7-0-mm-bl-1x50g7-2-54-p180556.html?&nbc=1) |

# Cables
Additionally two cables are needed to connect J134_IN and J138_IN to the WPC Power Driver Board:

| Ref | Value | Component | Link |
|-----|-------|-----------|------|
| J134, J134_IN |  | Molex_KK 9 Pins 2.54mm  | [538-10-11-2093](https://www.mouser.ch/ProductDetail/538-10-11-2093) |
| J138, J138_IN |  | Molex_KK 9 Pins 3.96mm  | [538-26-03-4090](https://www.mouser.ch/ProductDetail/538-26-03-4090) |
|  |  | Trifurcon Crimp Terminals 3.96mm | [538-08-50-0189](https://www.mouser.ch/ProductDetail/538-08-50-0189) |
|  |  | Trifurcon Crimp Terminals 2.54mm | |

# Older Revisions

# v1.3

|Ref |Quantity |Value |Component |Link |
|-----|---------|-------|-----------|------|
|R1-R24 | 24 | 1k | Resistor SMD 805 | |
|R35-R42 | 8 | 2k | Resistor SMD 805 | |
|R43, R45, R47, R49, R51, R53, R55, R57 | 8 | 220 | Resistor SMD 805 | |
|R25, R27-R34, R44, R46, R48, R50, R52, R54, R56, R58-R66 | 25 | 10k | Resistor SMD 805 | |
|R26 | 1 | 0.22 | Resistor SMD 2512 | [756-LRMAP2512R20FT4](https://www.mouser.ch/ProductDetail/756-LRMAP2512R20FT4) |
| C1 | 1 | 1000uF | Capacitor THT | [667-EEU-FS1V102LB](https://www.mouser.ch/ProductDetail/667-EEU-FS1V102LB) |
|C2, C4 | 2| 0.33uF | Capacitor SMD | [80-C0805C334K3RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C334K3RAUTO) |
| C3 | 1 | 0.1uF | Capacitor SMD | [80-C0805C104J5RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C104J5RAUTO) |
| D1 | 1 | | Diode 1N4004 | [625-1N4004-E3-73](https://www.mouser.ch/ProductDetail/625-1N4004-E3-73) |
| D2-D9 | 8 | 4.7V | Zener Diode SOD-323 | [610-CMDZ5230B](https://www.mouser.ch/ProductDetail/610-CMDZ5230B) |
| U1, U2 | 2 | | 74HC165 SOIC-16 | [771-74HC165D-T](https://www.mouser.ch/ProductDetail/771-74HC165D-T) |
| U3 | 1 |  | LM7805 TO-220 | [511-L7805CV](https://www.mouser.ch/ProductDetail/511-L7805CV) |
| U5, U6 | 2 | | 74HC595 SOIC-16 | [771-74HC595D-T](https://www.mouser.ch/ProductDetail/771-74HC595D-T) |
| U7 | 1 | | ULN2803A SOIC-18 | [595-ULN2803ADWR](https://www.mouser.ch/ProductDetail/595-ULN2803ADWR) | 
|Q1-Q8 | 8 | | IRFR9024NTRPBF TO-252-2 | [942-IRFR9024NTRPBF](https://www.mouser.ch/ProductDetail/942-IRFR9024NTRPBF) |
|Q9-Q16 | 8 | | IRLR024NTRPBF TO-252-2 | [942-IRLR024NTRPBF](https://www.mouser.ch/ProductDetail/942-IRLR024NTRPBF) |
| F1 | 2 | 2A SB | Fuseholder6x32 | [693-0751.0062](https://www.mouser.ch/ProductDetail/693-0751.0062) |
| J1,J5,J7 | 3 | | Molex_KK 9 Pins 3.96mm | [538-09-65-2098](https://www.mouser.ch/ProductDetail/538-09-65-2098) |
| J2,J4,J6,J8 | 4 | | Molex_KK 9 Pins 2.54mm | [538-22-27-2091](https://www.mouser.ch/ProductDetail/538-22-27-2091) |
| J3 | 1 | | Molex_KK-41791-02_02x3.96mm_Straight |  |
| J9 | 1 | | Molex_KK-41791-03_03x3.96mm_Straight |  |
| SW1 | 1 | | DIP Switch 4 Positions | [710-418117270904](https://www.mouser.ch/ProductDetail/710-418117270904)|
| A1 | 1 | | Arduino nano | [992-ARD-NANO30NP](https://www.mouser.ch/ProductDetail/992-ARD-NANO30NP) or [Generica](https://www.aliexpress.com/item/Freeshipping-Nano-3-0-controller-compatible-for-arduino-nano-CH340-USB-driver-NO-CABLE/32818544709.html?spm=2114.search0104.3.1.8cfb4bcrAorKM&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10344_10068_10342_10343_10340_10341_10084_10617_10083_10616_10618_10615_10307_10134_10313_10059_10534_100031_10103_441_10624_442_10623_10622_10621_10620_10142,searchweb201603_25,ppcSwitch_2&algo_expid=122825c4-60a0-4b55-8694-d991fdfa0a4d-0&algo_pvid=122825c4-60a0-4b55-8694-d991fdfa0a4d&priceBeautifyAB=1)|

## v1.1

This is the BOM for PCB v1.1.

|Ref |Value |Component |Link |
|-----|-------|-----------|------|
| C1, C3 | 0.33uF | Capacitor SMD | [80-C0805C334K3RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C334K3RAUTO) |
| C2 | 0.1uF | Capacitor SMD | [80-C0805C104J5RAUTO](https://www.mouser.ch/ProductDetail/80-C0805C104J5RAUTO) |
| C4 | 1000uF | Capacitor THT | [667-EEU-FS1V102LB](https://www.mouser.ch/ProductDetail/667-EEU-FS1V102LB) |
| D1 | | LED 0805 | [630-HSML-C170-T0000](https://www.mouser.ch/ProductDetail/630-HSML-C170-T0000) |
| D2 |  | 1N4004 | [625-1N4004-E3-73](https://www.mouser.ch/ProductDetail/625-1N4004-E3-73) |
| F1 | 5A SB | Fuseholder6x32 | [576-01000020Z](https://www.mouser.ch/ProductDetail/576-01000020Z) |
| J1,J4,J7 |  | Molex_KK 9 Pins 3.96mm | [538-09-65-2098](https://www.mouser.ch/ProductDetail/538-09-65-2098) |
| J2,J5,J6,J8 |  | Molex_KK 9 Pins 2.54mm | [538-22-27-2091](https://www.mouser.ch/ProductDetail/538-22-27-2091) |
| J3 |  | Molex_KK-41791-02_02x3.96mm_Straight | [538-09-93-0200](https://www.mouser.ch/ProductDetail/538-09-93-0200) |
| J9 |  | Molex_KK-41791-03_03x3.96mm_Straight | [538-09-52-4034](https://www.mouser.ch/ProductDetail/538-09-52-4034) |
| Q1-Q8 |  | 2N3904 | [833-2N3904-AP](https://www.mouser.ch/ProductDetail/833-2N3904-AP) |
| Q9-Q16 |  | FQP27P06 | [512-FQP27P06](https://www.mouser.ch/ProductDetail/512-FQP27P06) |
| Q17-Q24 |  | FQP30N06L | [512-FQP30N06](https://www.mouser.ch/ProductDetail/512-FQP30N06) |
| R1-R8 | 1k | Resistors 0805 | [603-RC0805JR-7W1KL](https://www.mouser.ch/ProductDetail/603-RC0805JR-7W1KL) |
| R10-R18 | 10k | Resistors 0805 | [603-RC0805JR-7W10KL](https://www.mouser.ch/ProductDetail/603-RC0805JR-7W10KL) |
| R9, R21-R28 | 220 | Resistors 0805 | [81-BLM21AG221BH1D](https://www.mouser.ch/ProductDetail/81-BLM21AG221BH1D) |
| RN1 | 330 | Resistors Array SIP9 | [652-4609X-1LF-330](https://www.mouser.ch/ProductDetail/652-4609X-1LF-330) |
| RN3 | 2k 0.2W | Resistors Array SIP9 | [652-4309R-1LF-2K](https://www.mouser.ch/ProductDetail/652-4309R-1LF-2K) |
| RN2,4,5,6 | 10k | Resistors Array SIP9 | [652-4609X-1LF-10K](https://www.mouser.ch/ProductDetail/652-4609X-1LF-10K) |
| SW1 |  | DIP Switch 4 Positions | [710-418117270904](https://www.mouser.ch/ProductDetail/710-418117270904) |
| U1,2 |  | 74HC165 | [757-TC74HC165AFELF](https://www.mouser.ch/ProductDetail/757-TC74HC165AFELF) |
| U3 |  | 5V Step down regulator | [580-OKI78SR5-1.5W36C](https://www.mouser.ch/ProductDetail/580-OKI78SR5-1.5W36C) |
| U4 |  | arduino nano | [992-ARD-NANO30NP](https://www.mouser.ch/ProductDetail/992-ARD-NANO30NP) or [Generica](https://www.aliexpress.com/item/Freeshipping-Nano-3-0-controller-compatible-for-arduino-nano-CH340-USB-driver-NO-CABLE/32818544709.html?spm=2114.search0104.3.1.8cfb4bcrAorKM&ws_ab_test=searchweb0_0,searchweb201602_1_10065_10344_10068_10342_10343_10340_10341_10084_10617_10083_10616_10618_10615_10307_10134_10313_10059_10534_100031_10103_441_10624_442_10623_10622_10621_10620_10142,searchweb201603_25,ppcSwitch_2&algo_expid=122825c4-60a0-4b55-8694-d991fdfa0a4d-0&algo_pvid=122825c4-60a0-4b55-8694-d991fdfa0a4d&priceBeautifyAB=1)|
| U5,6 | 74HC595 | DIP-16 | [595-SN74HC595NE4](https://www.mouser.ch/ProductDetail/595-SN74HC595NE4) |

