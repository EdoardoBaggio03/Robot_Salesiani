# Robot Salesiani — scheda principale ESP32-S3 · Schema Rev A.1

Piattaforma robotica didattica basata su ESP32-S3-WROOM-1-N16R8. Questo file riassume
architettura, scelte progettuali, calcoli, verifiche e punti aperti dello schema elettrico.

**Stato:** schema elettrico Rev A.1 completo e verificato a livello di connettività.
**Non ancora validato per la produzione**: mancano layout PCB e collaudo al banco (vedi §9).

- Progetto EasyEDA Std (online): **ROBOT SALES** → `Sheet_1` (id `31dcc3c2eeec48a39dfb54a232f37f4b`), salvato il 2026-12-18.
- Simboli e footprint dalla libreria ufficiale JLCEDA/EasyEDA (https://easyeda.com); copyright della libreria: JLCEDA/EasyEDA.

## 1. Contenuto della cartella

| Percorso | Contenuto |
|---|---|
| `01_Schematic/Schematic_ROBOT-SALES_2026-12-18.pdf` | Schema completo (PDF, da EasyEDA) |
| `01_Schematic/Schematic_ROBOT-SALES_2026-12-18.svg` / `.png` | Schema in formato vettoriale / immagine |
| `01_Schematic/ROBOT_SALES_Sheet_1_RevA1_EasyEDA_source.json` | Sorgente EasyEDA dello schema (backup, reimportabile in EasyEDA) |
| `01_Schematic/ROBOT_SALES_RevA1_check.json` | Esito del controllo schema: parti, codici LCSC, tutte le net |
| `02_BOM_Netlist/BOM_ROBOT-SALES_2026-12-18.csv` | BOM esportata da EasyEDA (UTF-16, tab) con codici LCSC |
| `02_BOM_Netlist/Sheet_1_2026-12-18.net` | Netlist Protel per il passaggio al PCB |
| `02_BOM_Netlist/Netlist_RevA1_readable.txt` | Netlist leggibile, una net per riga |
| `02_BOM_Netlist/Robot_Salesiani_RevA1_GPIO_BOM.xlsx` | Workbook Rev A.1: GPIO, interfacce, BOM con stock, modifiche, budget potenza, checklist |
| `02_BOM_Netlist/superseded/Robot_Salesiani_RevA_GPIO_BOM.xlsx` | Workbook Rev A (superato, conservato per tracciabilità) |
| `03_Documentation/README_Robot_Salesiani_RevA1.md` | Questo documento |

## 2. Architettura per blocchi (riquadri sul foglio)

| Blocco | Contenuto |
|---|---|
| 01 MCU + USB nativa | U1 ESP32-S3-WROOM-1-N16R8, 22 µF + 100 nF su 3V3, EN (10 k + 1 µF + RESET), GPIO0 (10 k + BOOT, nessun condensatore), USB-C 16 pin, Rd 5,1 k su CC1/CC2, USBLC6-2SC6, 22 Ω serie su D+/D− |
| 02 I²C | TCA9534 (0x20), MAX17048 (0x36), LSM6DS3TR-C (0x6A), pull-up 4,7 k su SDA/SCL |
| 03 Audio + display | MAX98357A + connettore altoparlante JST-PH, microfono I²S ICS-43434, header display SPI 1×8 con retroilluminazione PWM via AO3400A |
| 04 Feedback | 4× SK6812MINI-E con traslatore 74AHCT1G125 a 5 V + 330 Ω, tastiera analogica 4 tasti su ADC con filtro RC |
| 05 / 06 Trazione | 2× DRV8873HPWPR (PH/EN), sensing IPROPI → ADC con filtro, connettori motore JST-PH 2 pin, encoder JST-PH 4 pin con pull-up 10 k e filtro RC |
| 07 Espansioni | 3 slot pogo 5 pin (Front, Top/Rear, Bottom): selettore 3V3/5V, PPTC 500 mA, 100 Ω serie su SDA/SCL/ID, USBLC6-4SC6 |
| 08 Batteria / caricatore | BQ25606RGER con power-path, NTC 10 k, LED stato, ingressi USB e dock con diodi SS54, batteria su JST-VH 10 A |
| 09 Interruttore / inibizione / 3V3 | Interruttore principale (solo segnale enable), inibizione hardware motori, buck TLV62569 per il 3V3 |
| 10 Boost logica | TPS61023DRLR, SYS → 5 V |
| 11 Boost motori | TPS61088RHLR, BAT → VM 6 V, TVS SMBJ7.0A + 2×220 µF |

### Albero di alimentazione

```
USB-C VBUS ─SS54─┐
Dock 5 V ──SS54──┴─ EXT ─► BQ25606 ─► SYS ─► TPS61023 ─► 5 V ─► TLV62569 ─► 3V3
                    │           │                          (LED, ampli, slot a 5 V)  (ESP32, sensori, slot a 3V3)
                    │           └─► BAT (cella 1S, JST-VH) ─► TPS61088 ─► VM 6 V ─► DRV8873 ×2
                    └─► Q6: EXT presente ⇒ MOT_EN basso (boost motori e driver spenti)
```

## 3. Mappa GPIO ESP32-S3 (verificata sullo schema)

Nessun conflitto: GPIO35/36/37 (PSRAM ottale) e i pin di strapping GPIO3/45/46 hanno il flag No-Connect;
GPIO0 è usato solo per BOOT; GPIO19/20 per la USB nativa.

| Pad | Simbolo | GPIO | Net | Interfaccia | Funzione / vincolo |
|---|---|---|---|---|---|
| 1 | GND | — | GND | PWR | Module ground |
| 2 | 3V3 | — | 3V3 | PWR | 3.3 V from U14. Module bypass: C1 22 µF and C2 100 nF. |
| 3 | EN | — | ESP_EN | IN | 10 kΩ pull-up, 1 µF to ground; SW1 resets the MCU. |
| 4 | IO4 | GPIO4 | ISEN_L | ADC1 CH3 | Left motor current mirror, scaled and filtered. |
| 5 | IO5 | GPIO5 | ISEN_R | ADC1 CH4 | Right motor current mirror, scaled and filtered. |
| 6 | IO6 | GPIO6 | ID_FRONT | ADC1 CH5 / PWM | Front bay: module ID or PWM output, 3.3 V logic. |
| 7 | IO7 | GPIO7 | ID_TOP | ADC1 CH6 / PWM | Top / rear bay: module ID or PWM output, 3.3 V logic. |
| 8 | IO15 | GPIO15 | L_PWM | PWM out | Left motor EN / PWM. Hold low during startup. |
| 9 | IO16 | GPIO16 | L_PH | OUT | Left direction / phase. Hold low at reset. |
| 10 | IO17 | GPIO17 | R_PWM | PWM out | Right motor EN / PWM. Hold low during startup. |
| 11 | IO18 | GPIO18 | R_PH | OUT | Right motor direction / phase. |
| 12 | IO8 | GPIO8 | ID_BOTTOM | ADC1 CH7 / PWM | Bottom bay: module ID or PWM output, 3.3 V logic. |
| 13 | IO19 | GPIO19 | USB_DM | USB | D− to R5 and D1; both USB-C plug orientations. |
| 14 | IO20 | GPIO20 | USB_DP | USB | D+ to R6 and D1; both USB-C plug orientations. |
| 15 | IO3 | GPIO3 | NC | Strap | No external load or routing. No-Connect cross placed. |
| 16 | IO46 | GPIO46 | NC | Strap | No external load or routing. No-Connect cross placed. |
| 17 | IO9 | GPIO9 | KEY_ADC | ADC1 CH8 | Key ladder: FWD, LEFT, RIGHT and OK. Allow 50 ms to settle. |
| 18 | IO10 | GPIO10 | LCD_BL | PWM out | Display backlight transistor drive. |
| 19 | IO11 | GPIO11 | LCD_MOSI | SPI out | Display data to MOSI. Write-only interface. |
| 20 | IO12 | GPIO12 | LCD_SCK | SPI out | Display serial clock. |
| 21 | IO13 | GPIO13 | IMU_INT | IN | LSM6DS3TR interrupt. |
| 22 | IO14 | GPIO14 | RGB_DATA | RMT out | LED chain via level shifter and 330 Ω resistor. |
| 23 | IO21 | GPIO21 | I2S_WS | I²S out | Shared stereo word-select clock to mic and amp. |
| 24 | IO47 | GPIO47 | I2S_BCK | I²S out | Shared bit clock to microphone and amplifier. |
| 25 | IO48 | GPIO48 | I2S_MIC | I²S in | MEMS microphone serial data into MCU. |
| 26 | IO45 | GPIO45 | NC | Strap | No external load or routing. No-Connect cross placed. |
| 27 | IO0 | GPIO0 | BOOT_N | BOOT only | SW2 to ground. 10 kΩ pull-up; no capacitor. |
| 28 | IO35 | GPIO35 | NC | Octal PSRAM | Reserved by N16R8. No-Connect cross placed. |
| 29 | IO36 | GPIO36 | NC | Octal PSRAM | Reserved by N16R8. No-Connect cross placed. |
| 30 | IO37 | GPIO37 | NC | Octal PSRAM | Reserved by N16R8. No-Connect cross placed. |
| 31 | IO38 | GPIO38 | ENC_LA | PCNT in | Left quadrature encoder, channel A. |
| 32 | IO39 | GPIO39 | ENC_LB | PCNT in | Left quadrature encoder, channel B. |
| 33 | IO40 | GPIO40 | ENC_RA | PCNT in | Right quadrature encoder, channel A. |
| 34 | IO41 | GPIO41 | ENC_RB | PCNT in | Right quadrature encoder, channel B. |
| 35 | IO42 | GPIO42 | DISP_DC | OUT | Display data / command, direct to H1.6. |
| 36 | RXD0 | GPIO44 | DISP_CS | OUT | Display chip select, active low to H1.5. External 10 kΩ pull-up; UART0 RX unavailable. |
| 37 | TXD0 | GPIO43 | I2S_SPK | I²S out | I²S data to amplifier DIN. Boot ROM may print here; keep AMP_EN low until initialized. |
| 38 | IO2 | GPIO2 | I2C_SCL | I²C OD | Shared SCL. Single main 4.7 kΩ pull-up to 3.3 V. |
| 39 | IO1 | GPIO1 | I2C_SDA | I²C OD | Shared SDA. Single main 4.7 kΩ pull-up to 3.3 V. |
| 40 | GND | — | GND | PWR | Module ground. |
| 41 | EPAD | — | GND | EPAD | Exposed pad tied to GND; thermal vias at layout. |

## 4. Bus I²C, expander e connettori

| Rif | Bus | Pin | Segnale | Note |
|---|---|---|---|---|
| U2 | 0x20 | P0 | L_FLT_N | Left driver nFAULT, active low. Read periodically; INT not routed. |
| U2 | 0x20 | P1 | R_FLT_N | Right driver nFAULT, active low. Read periodically. |
| U2 | 0x20 | P2 | DISP_RST | Hold low at power-up; release per the selected panel specification. |
| U2 | 0x20 | P3 | RUN_REQ | Through R63 to MOT_EN. EXT clamps MOT_EN low regardless of P3. Clear request on connection to prevent restart. |
| U2 | 0x20 | P4 | AMP_EN | Enable only after configuring I²S. GPIO43 carries ROM messages during startup. |
| U2 | 0x20 | P5 | PG_N | BQ25606 power-good, active low, 10 kΩ to 3V3. LOW = external 5 V present (motors are already hardware-inhibited). |
| U2 | 0x20 | P6 – P7 | NC | Not routed; NC flags. Configure as outputs driven low after initialization. |
| U3 | 0x36 | SDA / SCL | I2C | MAX17048 on the protected battery. ALRT unused. Poll state of charge and voltage. |
| U4 | 0x6A | INT1 | IMU_INT | LSM6DS3TR-C, SA0 low. Interrupt direct to GPIO13. |
| H1 | SPI | 1 – 8 | LCD | 3V3, GND, LCD_SCK, LCD_MOSI, DISP_CS, DISP_DC, DISP_RST, BL_K. Use a current-limited backlight with exposed cathode. |
| 3 bays | I²C | 1 – 5 | Expansion | GND, fused VCC, SDA, SCL, ID/PWM. Fit only one selector shunt per bay, 1–2 for 3.3 V or 2–3 for 5 V. Always use 3.3 V signal levels. |
| Motor A/B | PCNT | 1 – 4 | Encoder | 3V3, GND, ENC_A, ENC_B. Check edge rate with the intended cable. |
| CN7 | Power | 1 / 2 | BAT / GND | 10 A JST-VH with AWG16 harness. Bond the 10 kΩ / B3435 NTC (BQ25606 TS) to the protected cell. |
| CN6 | Power | 1 / 2 | DOCK5 / GND | No fitted header or paste on target lands. Specify ENIG, verify contact aperture and dock alignment. Magnet retention is mechanical. |
| U13 | Charger | STAT / PG | CHG_STAT_N / PG_N | Red = charging (STAT low). Blue = valid input (PG low). Both powered from EXT, so they draw nothing on battery. |

Pinout slot di espansione (tutti e tre identici): 1 GND · 2 VCC (3V3 o 5 V, protetto) · 3 SDA · 4 SCL · 5 GPIO_ID.

## 5. Calcoli e valori principali

- **Caricatore BQ25606** (datasheet TI): corrente di carica \(I_{CHG} = K_{ICHG}/R_{ICHG} = 677/453 \approx 1{,}49\ \mathrm{A}\); limite d'ingresso \(I_{INDPM} = K_{ILIM}/R_{ILIM} = 478/240 \approx 1{,}99\ \mathrm{A}\) (D+/D− del caricatore scollegati ⇒ adattatore "unknown", vale ILIM).
  VSET aperto ⇒ 4,208 V. Timer di sicurezza fast-charge 10 h. TS: 5,23 k (REGN→TS) e 30,1 k (TS→GND) con NTC 10 k B3435:
  carica sospesa sotto 0 °C e sopra 60 °C, ICHG/2 tra 0 e 10 °C, 4,05 V tra 45 e 60 °C. Tempo di carica stimato per 3000 mAh ≈ 2,5 h.
- **Boost logica TPS61023**: \(V_{OUT} = 0{,}595 \times (1 + 750\,\mathrm{k}/100\,\mathrm{k}) \approx 5{,}06\ \mathrm{V}\). Limite di valle 3,7 A ⇒ circa 2 A a 5 V con SYS a 3,5 V.
- **Boost motori TPS61088**: VM = 6 V, obiettivo 3,5 A di picco (2 motori × 1,5 A in stallo). Ingresso stimato in stallo doppio con cella a 3 V e rendimento 90 %: \(3 \times 6 / (0{,}9 \times 3) \approx 6{,}7\ \mathrm{A}\).
- **Sensing corrente DRV8873**: IPROPI1+IPROPI2 su 1 k verso GND, \(V = 1{,}5\ \mathrm{A} \times 1\,\mathrm{k}\Omega / 1100 \approx 1{,}36\ \mathrm{V}\) allo stallo, filtro 1 k / 10 nF verso l'ADC.
- **Tastiera analogica** (pull-up 10 k su 3,3 V): FWD ≈ 0,30 V, LEFT ≈ 1,06 V, RIGHT ≈ 1,65 V, OK ≈ 2,27 V, a riposo 3,3 V.
- **Protezione VM**: SMBJ7.0A (standoff 7 V, clamp ≈ 12 V a Ipp) all'ingresso VM vicino a U8; 220 µF / 16 V accanto a ciascun DRV8873.

## 6. Storico revisioni

| Rev | Modifiche |
|---|---|
| A | Schema completo: MCU, USB-C, MCP73833 + load-sharing a P-MOSFET, due TPS61088 (6 V motori, 5 V logica), driver, sensori, HMI, 3 slot. DC e CS del display spostati su GPIO42/GPIO44; nFAULT, reset display, richiesta motori e abilitazione ampli sul TCA9534. |
| A.1 | (1) MCP73833 + load-sharing → BQ25606 con power-path, 1,49 A, timer 10 h, NTC. (2) TVS SMBJ7.0A + 2×220 µF su VM. (3) Traslatore 74AHCT1G125 per i LED: già presente dalla Rev A, verificato. (4) Seconda TPS61088 → TPS61023 (la TPS61022 è esaurita su LCSC). PG_N del caricatore su TCA9534 P5. |

## 7. Verifiche eseguite (Rev A.1)

- Controllo schema EasyEDA: 211 simboli, 0 pin scollegati, 0 problemi segnalati.
- Confronto completo pin-per-pin: 678 terminazioni corrispondono alla net prevista, inclusi 32 pin No-Connect intenzionali.
- Ogni parte ha codice LCSC e footprint collegato dalla libreria ufficiale EasyEDA; stock LCSC verificato il 2026-12-18 per tutti i 65 codici (dettaglio e orario nel workbook, foglio "Stock BOM"). Lo stock non è una prenotazione.
- CN6 (piazzole dock) è DNP: solo footprint, escluso dalla BOM di montaggio.

## 8. BOM con stock LCSC (2026-12-18)

| LCSC | Qtà | Riferimenti | MPN | Footprint | Stock | Verifica UTC |
|---|---|---|---|---|---|---|
| C107369 | 1 | C53 | CL05A225KP5NSNC | C0402 | 852,920 | 2026-12-18 10:22 UTC |
| C111212 | 3 | D2, D3, D4 | USBLC6-4SC6 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL | 18,895 | 2026-12-18 10:22 UTC |
| C11702 | 5 | R21, R28, R29, R37, R38 | 0402WGF1001TCE | R0402 | 9,603,400 | 2026-12-18 10:22 UTC |
| C122545 | 1 | R76 | 0402WGF7503TCE | R0402 | 140,900 | 2026-12-18 10:22 UTC |
| C131334 | 2 | CN3, CN5 | B4B-PH-K-S(LF)(SN) | CONN-TH_B4B-PH-K-S | 96,110 | 2026-12-18 10:22 UTC |
| C131337 | 3 | CN1, CN2, CN4 | B2B-PH-K-S(LF)(SN) | CONN-TH_B2B-PH-K-S | 313,160 | 2026-12-18 10:22 UTC |
| C146125 | 0 | CN6 | XH-2P | CONN-SMD_2P-P2.54_XH2.54-2AB | 11,856 | 2026-12-18 10:22 UTC |
| C15195 | 3 | C26, C37, C55 | CL05B103KB5NNNC | C0402 | 2,700 | 2026-12-18 10:22 UTC |
| C1523 | 4 | C28, C29, C39, C40 | 0402B102K500NT | C0402 | 668,200 | 2026-12-18 10:22 UTC |
| C1546 | 1 | C56 | 0402CG101J500NT | C0402 | 1,226,400 | 2026-12-18 10:22 UTC |
| C160315 | 1 | CN7 | B2P-VH(LF)(SN) | CONN-TH_B2P-VH-LF-SN | 241,130 | 2026-12-18 10:22 UTC |
| C163217 | 1 | U14 | TLV62569DRLR | SOT-563_L1.6-W1.2-P0.50-LS1.6-BL | 2,735 | 2026-12-18 10:22 UTC |
| C165948 | 1 | USBC1 | TYPE-C-31-M-12 | USB-C_SMD-TYPE-C-31-M-12_1 | 245,120 | 2026-12-18 10:22 UTC |
| C18197910 | 3 | U10, U11, U12 | PZ254-1-03-Z-2.5-G1 | HDR-TH_3P-P2.54-V-M | 1,160 | 2026-12-18 10:22 UTC |
| C20617903 | 1 | U7 | SN74AHCT1G125DBVR(UMW) | SOT-23-5_L3.0-W1.5-P0.95-LS2.8-BL | 14,320 | 2026-12-18 10:22 UTC |
| C20917 | 2 | Q1, Q6 | AO3400A | SOT-23-3_L2.9-W1.3-P1.90-LS2.4-BR | 733,615 | 2026-12-18 10:22 UTC |
| C2150604 | 2 | U8, U9 | DRV8873HPWPR | HTSSOP-24_L7.8-W4.4-P0.65-LS6.4-BL-EP5.2 | 374 | 2026-12-18 10:22 UTC |
| C224024 | 1 | D7 | SMBJ7.0A | SMB_L4.6-W3.6-LS5.3-RD | 7,585 | 2026-12-18 10:22 UTC |
| C22452 | 4 | D5, D6, D9, D10 | SS54 | SMA_L4.4-W2.8-LS5.4-R-RD | 1,252,900 | 2026-12-18 10:22 UTC |
| C2286 | 1 | LED5 | KT-0603R | LED-SMD_L1.6-W0.8-R-RD | 7,167,700 | 2026-12-18 10:22 UTC |
| C2288 | 1 | LED6 | KT-0603B | LED0603-RD | 291,450 | 2026-12-18 10:22 UTC |
| C23733 | 1 | C45 | CL05A475MP5NRNC | C0402 | 6,600 | 2026-12-18 10:22 UTC |
| C25076 | 14 | R16, R31, R33, R40, R42, R43, R44, R45, R47, R48, R49, R51, R52, R53 | 0402WGF1000TCE | R0402 | 4,002,100 | 2026-12-18 10:22 UTC |
| C25092 | 2 | R5, R6 | 0402WGF220JTCE | R0402 | 2,899,700 | 2026-12-18 10:22 UTC |
| C25094 | 1 | R55 | 0402WGF2400TCE | R0402 | 284,000 | 2026-12-18 10:22 UTC |
| C25104 | 1 | R18 | 0402WGF3300TCE | R0402 | 1,346,900 | 2026-12-18 10:22 UTC |
| C25741 | 7 | R15, R17, R19, R61, R66, R72, R77 | 0402WGF1003TCE | R0402 | 4,724,000 | 2026-12-18 10:22 UTC |
| C25744 | 25 | R1, R2, R9, R10, R11, R12, R13, R14, R20, R23, R26, R27, R30, R32, R35, R36, R39, R41, R46, R50, R54, R60, R62, R69, R75 | 0402WGF1002TCE | R0402 | 8,566,700 | 2026-12-18 10:22 UTC |
| C25750 | 1 | R68 | 0402WGF1203TCE | R0402 | 436,800 | 2026-12-18 10:22 UTC |
| C25764 | 2 | R70, R71 | 0402WGF2003TCE | R0402 | 1,628,600 | 2026-12-18 10:22 UTC |
| C25768 | 3 | R24, R25, R34 | 0402WGF2202TCE | R0402 | 1,026,500 | 2026-12-18 10:22 UTC |
| C25770 | 1 | R67 | 0402WGF2703TCE | R0402 | 62,400 | 2026-12-18 10:22 UTC |
| C25792 | 1 | R64 | 0402WGF4702TCE | R0402 | 2,037,300 | 2026-12-18 10:22 UTC |
| C25879 | 3 | R63, R73, R74 | 0402WGF2201TCE | R0402 | 1,479,700 | 2026-12-18 10:22 UTC |
| C25900 | 3 | R7, R8, R22 | 0402WGF4701TCE | R0402 | 7,243,400 | 2026-12-18 10:22 UTC |
| C25905 | 2 | R3, R4 | 0402WGF5101TCE | R0402 | 5,964,400 | 2026-12-18 10:22 UTC |
| C25907 | 1 | R57 | 0402WGF5231TCE | R0402 | 177,700 | 2026-12-18 10:22 UTC |
| C2682616 | 1 | U3 | MAX17048G+T10 | TDFN-8_L2.0-W2.0-P0.50-BL-EP1.2 | 39,387 | 2026-12-18 10:22 UTC |
| C27009 | 1 | R65 | 0402WGF4533TCE | R0402 | 493,100 | 2026-12-18 10:22 UTC |
| C270599 | 1 | R56 | 0402WGF4530TCE | R0402 | 8,100 | 2026-12-18 10:22 UTC |
| C2894928 | 3 | H2, H3, H4 | PZ254-1-05-Z-8.5 | HDR-TH_5P-P2.54-V-M | 1,760 | 2026-12-18 10:22 UTC |
| C2913202 | 1 | U1 | ESP32-S3-WROOM-1-N16R8 | WIRELM-SMD_ESP32-S3-WROOM-1 | 19,557 | 2026-12-18 10:22 UTC |
| C29402 | 1 | R58 | 0402WGF3012TCE | R0402 | 136,300 | 2026-12-18 10:22 UTC |
| C374063 | 1 | U13 | BQ25606RGER | VQFN-24_L4.0-W4.0-P0.50-TL-EP2.8 | 4,463 | 2026-12-18 10:22 UTC |
| C380307 | 4 | C20, C31, C46, C54 | TCC0402X7R473K160AT | C0402 | 1,820 | 2026-12-18 10:22 UTC |
| C431540 | 1 | SW7 | MSK12C02 | SW-TH_MSK12C02 | 224,550 | 2026-12-18 10:22 UTC |
| C45783 | 23 | C1, C9, C12, C24, C25, C35, C36, C47, C48, C50, C51, C58, C59, C61, C62, C63, C65, C66, C67, C68, C70, C71, C72 | CL21A226MAQNNNE | C0805 | 636,580 | 2026-12-18 10:22 UTC |
| C473423 | 2 | C76, C77 | VZH221M1CTR-0607L | CAP-SMD_BD6.3-L6.6-W6.6-FD | 965 | 2026-12-18 10:22 UTC |
| C5149201 | 4 | LED1, LED2, LED3, LED4 | SK6812MINI-E | LED-SMD_4P-L3.2-W2.8-LS5.9_SK6812MINI-E | 230,560 | 2026-12-18 10:22 UTC |
| C5156435 | 1 | H1 | PZ254-1-08-Z-C | HDR-TH_8P-P2.54-V-M-3 | 465 | 2026-12-18 10:22 UTC |
| C52923 | 7 | C3, C18, C19, C21, C30, C32, C44 | CL05A105KA5NQNC | C0402 | 1,794,600 | 2026-12-18 10:22 UTC |
| C5349664 | 2 | L3, L4 | APH0420T1R0M | IND-SMD_L4.4-W4.2 | 39,700 | 2026-12-18 10:22 UTC |
| C5349665 | 1 | L1 | APH0420T2R2M | IND-SMD_L4.4-W4.0_PHC0420 | 161,035 | 2026-12-18 10:22 UTC |
| C5439718 | 1 | R59 | MF52B103F3435L100 | RES-TH_BD2.8_NTC-10K | 1,835 | 2026-12-18 10:22 UTC |
| C5656610 | 1 | U6 | ICS-43434 | MIC-SMD_6P-L3.5-W2.7-P0.90-BL | 4,860 | 2026-12-18 10:22 UTC |
| C60474 | 29 | C2, C4, C5, C6, C7, C8, C10, C11, C13, C14, C15, C16, C17, C22, C23, C27, C33, C34, C38, C41, C42, C43, C49, C52, C57, C60, C64, C69, C73 | CC0402KRX7R7BB104 | C0402 | 431,300 | 2026-12-18 10:22 UTC |
| C6609502 | 1 | L2 | XAL7070-102MEC | IND-SMD_L7.5-W7.2-1 | 116 | 2026-12-18 10:22 UTC |
| C720477 | 6 | SW1, SW2, SW3, SW4, SW5, SW6 | TS-1088-AR02016 | SW-SMD_L3.9-W3.0-P4.45 | 1,032,820 | 2026-12-18 10:22 UTC |
| C7519 | 1 | D1 | USBLC6-2SC6 | SOT-23-6_L2.9-W1.6-P0.95-LS2.8-BL | 2,390 | 2026-12-18 10:22 UTC |
| C75464 | 3 | F1, F2, F3 | MF-NSMF050-2 | F1206 | 64,960 | 2026-12-18 10:22 UTC |
| C783615 | 1 | U2 | TCA9534PWR | TSSOP-16_L5.0-W4.4-P0.65-LS6.4-BL | 13,218 | 2026-12-18 10:22 UTC |
| C87357 | 1 | U15 | TPS61088RHLR | VQFN-20_L4.6-W3.6-P0.50-BL | 1,213 | 2026-12-18 10:22 UTC |
| C910544 | 1 | U5 | MAX98357AETE+T | TQFN-16_L3.0-W3.0-P0.50-BL-EP1.5 | 18,831 | 2026-12-18 10:22 UTC |
| C919459 | 1 | U16 | TPS61023DRLR | SOT-563_L1.6-W1.2-P0.50-LS1.6-BR | 34,020 | 2026-12-18 10:22 UTC |
| C967633 | 1 | U4 | LSM6DS3TR-C | LGA-14_L3.0-W2.5-P0.50-TL | 14,003 | 2026-12-18 10:22 UTC |

## 9. Punti aperti prima di PCB e produzione

1. **Sorgente USB**: con sole Rd sul CC, una porta USB standard garantisce 500 mA; il limite a 2 A richiede alimentatore 5 V / 2 A o il dock. Su sorgenti deboli il BQ25606 riduce la corrente (VINDPM).
2. **Budget 5 V (~2 A)**: 3V3, ampli, LED e slot impostati a 5 V condividono la TPS61023: il firmware o i jumper devono evitare tre slot a 500 mA a 5 V contemporaneamente.
3. **Boost motori**: ricontrollare la stabilità della TPS61088 con i 440 µF aggiunti; provare stallo doppio, frenata PWM e inversione, verificando che VM resti sotto il clamp della TVS.
4. **Caricatore**: misurare corrente reale, soglie NTC con la cella scelta, caduta dei diodi d'ingresso, temperatura del BQ25606, comportamento del timer.
5. **Stato spento**: con l'interruttore OFF, VM resta ≈ BAT (la TPS61088 non disconnette l'uscita) e i driver sono in sleep: misurare l'assorbimento totale dalla batteria.
6. **Layout PCB**: anelli di commutazione stretti (caricatore e due boost), via termici sotto BQ25606 / TPS61088 / DRV8873, TVS e bulk all'ingresso VM, coppia USB 90 Ω, keep-out antenna ESP32, cablaggio batteria AWG16 su JST-VH.
7. **Meccanica**: dock magnetico (allineamento, magneti, piazzole ENIG) e NTC incollata alla cella.

## 10. Note firmware

- Avvio: tenere bassi L_PWM/R_PWM, RUN_REQ e AMP_EN; caricare a zero il registro uscite del TCA9534 prima di impostarne la direzione.
- GPIO43 (TXD0) è usato per I²S verso l'ampli: la ROM può stamparci messaggi al boot ⇒ abilitare AMP_EN solo dopo l'inizializzazione I²S.
- GPIO44 (RXD0) è DISP_CS: UART0 RX non disponibile; programmazione e debug via USB nativa.
- Leggere nFAULT (P0/P1) e PG_N (P5) del TCA9534 periodicamente (INT non collegato). PG_N basso = 5 V esterno presente; i motori sono già bloccati in hardware.
- MAX17048 per stato di carica e tensione; LSM6DS3TR-C con interrupt su GPIO13.
