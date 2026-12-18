# 01 — MASTER SPECIFICATION · Robot Salesiani (Rev A.1)

> **Documento Master di Progetto** — Piattaforma robotica educativa STEM modulare per la Scuola Secondaria di Primo Grado (11–14 anni)  
> **Revisione Hardware di Riferimento:** Scheda Principale `ESP32-S3` · **Rev A.1** (2026-12-18)  
> **Stato:** Schema elettrico verificato (211 simboli, 678 terminazioni, 0 errori ERC); layout PCB 2 strati in completamento (JLCPCB PCBA Top-side); scocca industriale in fase di modellazione CAD (Autodesk Fusion).

---

## 1. Sintesi Esecutiva & Visione Didattica

**Robot Salesiani** è un rover educativo compatto a baricentro basso (*pebble form-factor*), progettato specificamente per i laboratori STEM, di informatica e di robotica educativa della Scuola Secondaria di Primo Grado (età **11–14 anni**).

### Obiettivi Pedagogici (11–14 anni)
1. **Coding Unplugged (avvio immediato senza PC):** tramite i 4 pulsanti tattili ergonomici disposti a croce (`FWD`, `LEFT`, `RIGHT`, `OK`), il display IPS a colori e la barra luminosa a 4 LED RGB, gli studenti possono programmare sequenze motorie direttamente a bordo del robot, ricevendo feedback visivo e sonoro istantaneo.
2. **Coding a Blocchi & MicroPython / C++:** connessione tramite USB-C nativa (programmazione + debug senza convertitore USB-UART esterno) o Wi-Fi/BLE integrati su ESP32-S3, compatibile con ambienti visuali (Blockly / Scratch-like) e testuali (MicroPython, Arduino/ESP-IDF).
3. **Meccatronica & Controllo a Ciclo Chiuso:** grazie ai doppi encoder magnetici in quadratura e all'IMU a 6 assi (`LSM6DS3TR-C`), gli studenti sperimentano odometria, controllo PID, percorsi geometrici precisi (con il modulo porta-penna plotter) e navigazione inerziale.
4. **Introduzione a Edge AI & Interazione Vocale:** la presenza di 8 MB di PSRAM ottale (`ESP32-S3-WROOM-1-N16R8`), microfono MEMS digitale I²S (`ICS-43434`) e amplificatore audio Classe D (`MAX98357A`) abilita attività didattiche su riconoscimento comandi vocali offline (*wake-word / keyword spotting*), sintesi sonora e interazione espressiva sul display IPS.
5. **Espandibilità Plug-and-Play (Zero Cavi Volanti):** 3 baie magnetiche pogo-pin a 5 pin con autoriconoscimento hardware (`GPIO_ID`) e protezioni integrate (PPTC + TVS) permettono di agganciare in sicurezza pinze, sensori ToF/ultrasuoni, porta-penna o line-follower senza rischio di inversioni di polarità o cortocircuiti in classe.

---

## 2. Architettura Hardware Completa (Rev A.1)

La piattaforma è costruita attorno a una **PCB principale unica, piana, a 2 strati (95,0 × 84,0 mm)**, ottimizzata per assemblaggio PCBA su singolo lato **Top** (JLCPCB) con piazzole `CN6` sul lato **Bottom** (ENIG, DNP) dedicate alla ricarica su dock magnetica.

### 2.1 Sottosistemi Principali

| Blocco | Componenti Chiave (Rif. / MPN / LCSC) | Funzione e Note Progettuali |
|---|---|---|
| **01 · MCU & USB Nativa** | `U1` **ESP32-S3-WROOM-1-N16R8** (`C2913202`), `USBC1` TYPE-C-31-M-12 (`C165948`), `D1` USBLC6-2SC6 (`C7519`) | Dual-core LX7 240 MHz, 16 MB Flash, 8 MB Octal PSRAM, Wi-Fi/BLE 5. USB nativa su GPIO19/20 con `R3/R4` 5,1 kΩ (Rd su CC1/CC2), `R5/R6` 22 Ω serie, ESD `D1`. Pulsanti `SW1` (RESET) e `SW2` (BOOT su GPIO0, senza condensatore). |
| **02 · Bus I²C & Sensori** | `U2` **TCA9534PWR** (`0x20`, `C783615`), `U3` **MAX17048G+T10** (`0x36`, `C2682616`), `U4` **LSM6DS3TR-C** (`0x6A`, `C967633`) | Bus I²C unico (GPIO1 SDA, GPIO2 SCL, pull-up `R7/R8` 4,7 kΩ). Expander I/O 8-bit (`U2`), Fuel Gauge LiPo ad alta precisione (`U3`), IMU 6-assi accelerometro + giroscopio con interrupt dedicato su GPIO13 (`U4`). |
| **03 · Audio I²S & Display** | `U5` **MAX98357AETE+T** (`C910544`), `U6` **ICS-43434** (`C5656610`), `H1` Header SPI 1×8 (`C5156435`), `Q1` AO3400A (`C20917`) | Amplificatore I²S 3 W su speaker 8 Ω (`CN1` JST-PH 2p); microfono MEMS I²S bottom-port (`U6`); display IPS a colori SPI write-only con controllo PWM retroilluminazione via `Q1` (`LCD_BL` su GPIO10). |
| **04 · HMI & Feedback** | `LED1..4` **SK6812MINI-E** / **SK6812mini-012** (`C5149201`), `U7` **SN74AHCT1G125** (`C20617903`), `SW3..6` TS-1088 (`C720477`) | 4× LED RGB indirizzabili a 5 V con traslatore di livello 3,3 V → 5 V (`U7`) e resistenza serie `R18` 330 Ω. 4 pulsanti utente a croce (`FWD`, `LEFT`, `RIGHT`, `OK`) su ladder resistivo analogico (`KEY_ADC` GPIO9). |
| **05/06 · Trazione & Odometria** | `U8, U9` **2× DRV8873HPWPR** (`C2150604`), `CN2/CN4` motori JST-PH 2p (`C131337`), `CN3/CN5` encoder JST-PH 4p (`C131334`) | Doppio driver H-bridge in modalità PH/EN con sensing di corrente `IPROPI` filtrato verso ADC (`ISEN_L/R`, 1,36 V a 1,5 A stallo). Encoder magnetici in quadratura su unità hardware `PCNT` con pull-up 10 kΩ e filtro RC. |
| **07 · 3 Baie Modulari** | `H2` (Front), `H3` (Top/Rear), `H4` (Bottom) 1×5 (`C2894928`), `U10..12` VSEL (`C18197910`), `F1..3` PPTC 500 mA (`C75464`), `D2..4` USBLC6-4SC6 (`C111212`) | Connettori 5 pin (`GND`, `VCC`, `SDA`, `SCL`, `GPIO_ID`). Ogni baia ha selezione 3,3 V / 5 V via jumper, fusibile autoripristinante PPTC 500 mA, resistenze serie 100 Ω su segnali e protezione ESD 4-canali. |
| **08 · Batteria & Ricarica** | `U13` **BQ25606RGER** (`C374063`), `D5/D6/D9/D10` SS54 (`C22452`), `CN7` JST-VH 10 A (`C160315`), `CN6` Dock Pads (DNP), `R59` NTC 10 kΩ B3435 (`C5439718`) | Caricatore switching LiPo 1S con *power-path* integrato (`SYS` separato da `BAT`), corrente di carica 1,49 A (`R56` 453 Ω), limite ingresso 1,99 A (`R55` 240 Ω), profilo termico JEITA tramite NTC incollata alla cella, timer di sicurezza 10 h. |
| **09 · Switch & Inibizione** | `SW7` **MSK12C02** (`C431540`), `Q6` AO3400A (`C20917`), `U14` **TLV62569DRLR** (`C163217`) | Interruttore principale su solo segnale di enable (zero correnti elevate sullo switch). Blocco hardware motori via `Q6`: presenza di 5 V su USB o Dock forza `MOT_EN` a livello basso. Buck sincrona 3,3 V (`U14`, `L1` 2,2 µH). |
| **10 · Boost Logica 5 V** | `U16` **TPS61023DRLR** (`C919459`), `L4` 1 µH 6 A (`C5349664`) | Eleva `SYS` a **5,06 V** (`R76` 750 kΩ / `R77` 100 kΩ), ~2 A disponibili a 5 V (per LED RGB, amplificatore audio, buck 3,3 V e baie impostate a 5 V). |
| **11 · Boost Motori 6 V** | `U15` **TPS61088RHLR** (`C87357`), `L2` XAL7070-102MEC 1 µH (`C6609502`), `D7` **SMBJ7.0A** (`C224024`), `C76/C77` 2×220 µF/16 V (`C473423`) | Eleva direttamente `BAT` a **VM = 6,0 V** fino a 3,5 A di picco (doppio stallo 2 × 1,5 A). Protetto da TVS `SMBJ7.0A` (standoff 7 V, clamp ~12 V) e 440 µF elettrolitici + ceramici vicino ai driver. |

---

### 2.2 Albero di Alimentazione (Power Tree)

```text
USB-C VBUS (5V) ──[SS54 D5/D6]──┐
                                ├─► EXT ──► BQ25606 (U13, Power-Path) ──► SYS ──► TPS61023 (U16) ──► 5.06V ──► TLV62569 (U14) ──► 3.3V
Dock 5V (CN6)  ──[SS54 D9/D10]──┘    │                │                                               │                              ├─ ESP32-S3, Sensori I2C
                                     │                │                                               ├─ SK6812 LED RGB (via U7)     ├─ Display IPS, Mic I2S
                                     │                │                                               ├─ MAX98357A Audio Amp         └─ Baie (se jumper 3V3)
                                     │                │                                               └─ Baie (se jumper 5V)
                                     │                └─► BAT (LiPo 1S 3000mAh, JST-VH CN7) ──► TPS61088 (U15) ──► VM 6.0V (TVS D7 + 440µF) ──► 2× DRV8873
                                     │                                                      └─► MAX17048 (U3, Fuel Gauge)
                                     └─► Q6 (Inibizione Hardware): EXT presente ⇒ MOT_EN = LOW (U15 + U8 + U9 spenti)
```

---

## 3. Mappa Completa GPIO, Bus I²C & Expander

### 3.1 Assegnazione GPIO — `ESP32-S3-WROOM-1-N16R8` (Verificata Rev A.1)

Nessun conflitto di strapping o PSRAM: `GPIO35/36/37` (Octal PSRAM) e `GPIO3/45/46` (strapping) hanno flag `No-Connect`.

| GPIO | Net Rev A.1 | Interfaccia | Direzione / Funzione & Vincoli Hardware |
|---|---|---|---|
| **GPIO0** | `BOOT_N` | Strap / In | Pulsante `SW2` (BOOT) verso GND; pull-up 10 kΩ, **nessun condensatore**. |
| **GPIO1** | `I2C_SDA` | I²C (OD) | Bus I²C condiviso (`U2`, `U3`, `U4`, 3 baie). Pull-up principale 4,7 kΩ (`R7`). |
| **GPIO2** | `I2C_SCL` | I²C (OD) | Clock I²C condiviso. Pull-up principale 4,7 kΩ (`R8`). |
| **GPIO3** | `NC` | Strap | Non connesso (flag NC). |
| **GPIO4** | `ISEN_L` | ADC1_CH3 | Sensing corrente motore sinistro (`U8 IPROPI`, 1 kΩ + filtro 1 kΩ/10 nF; 1,36 V @ 1,5 A). |
| **GPIO5** | `ISEN_R` | ADC1_CH4 | Sensing corrente motore destro (`U9 IPROPI`, 1 kΩ + filtro 1 kΩ/10 nF; 1,36 V @ 1,5 A). |
| **GPIO6** | `ID_FRONT` | ADC1_CH5 / PWM | Baia Frontale (`H2.5`): lettura resistore ID modulo o uscita PWM/servo 3,3 V. |
| **GPIO7** | `ID_TOP` | ADC1_CH6 / PWM | Baia Superiore/Posteriore (`H3.5`): lettura ID modulo o uscita PWM/servo 3,3 V. |
| **GPIO8** | `ID_BOTTOM` | ADC1_CH7 / PWM | Baia Inferiore (`H4.5`): lettura ID modulo o uscita PWM/digitale 3,3 V. |
| **GPIO9** | `KEY_ADC` | ADC1_CH8 | Tastiera analogica 4 tasti (pull-up 10 kΩ): `FWD` ≈ 0,30 V, `LEFT` ≈ 1,06 V, `RIGHT` ≈ 1,65 V, `OK` ≈ 2,27 V, riposo 3,30 V. |
| **GPIO10** | `LCD_BL` | PWM Out | Pilotaggio MOSFET `Q1` (AO3400A) per dimming retroilluminazione display IPS. |
| **GPIO11** | `LCD_MOSI` | SPI Out | Dati SPI verso display (`H1.4`), interfaccia write-only. |
| **GPIO12** | `LCD_SCK` | SPI Out | Clock SPI verso display (`H1.3`). |
| **GPIO13** | `IMU_INT` | Digital In | Interrupt hardware `INT1` da `LSM6DS3TR-C` (`U4`). |
| **GPIO14** | `RGB_DATA` | RMT Out | Catena 4× LED RGB via traslatore `U7` (74AHCT1G125) + `R18` 330 Ω. |
| **GPIO15** | `L_PWM` | PWM Out | Motore sinistro `EN/PWM` (`U8`). Tenere LOW all'avvio. |
| **GPIO16** | `L_PH` | Digital Out | Motore sinistro direzione `PH` (`U8`). Tenere LOW al reset. |
| **GPIO17** | `R_PWM` | PWM Out | Motore destro `EN/PWM` (`U9`). Tenere LOW all'avvio. |
| **GPIO18** | `R_PH` | Digital Out | Motore destro direzione `PH` (`U9`). |
| **GPIO19** | `USB_DM` | USB D− | USB nativa (programmazione + CDC) via `R5` 22 Ω e ESD `D1`. |
| **GPIO20** | `USB_DP` | USB D+ | USB nativa (programmazione + CDC) via `R6` 22 Ω e ESD `D1`. |
| **GPIO21** | `I2S_WS` | I²S Out | Word Select (LRCLK) condiviso tra `MAX98357A` (`U5`) e `ICS-43434` (`U6`). |
| **GPIO35–37** | `NC` | Octal PSRAM | Riservati internamente al modulo N16R8. Flag NC. |
| **GPIO38** | `ENC_LA` | PCNT In | Encoder sinistro canale A (`CN3.3`). |
| **GPIO39** | `ENC_LB` | PCNT In | Encoder sinistro canale B (`CN3.4`). |
| **GPIO40** | `ENC_RA` | PCNT In | Encoder destro canale A (`CN5.3`). |
| **GPIO41** | `ENC_RB` | PCNT In | Encoder destro canale B (`CN5.4`). |
| **GPIO42** | `DISP_DC` | Digital Out | Display Data/Command (`H1.6`). |
| **GPIO43** | `I2S_SPK` | I²S Out | Dati I²S verso `MAX98357A DIN`. *Nota: è TXD0, la ROM stampa al boot ⇒ abilitare `AMP_EN` solo dopo init I²S.* |
| **GPIO44** | `DISP_CS` | Digital Out | Display Chip Select (`H1.5`), pull-up 10 kΩ. *Nota: UART0 RX non disponibile.* |
| **GPIO45–46** | `NC` | Strap | Non connessi (flag NC). |
| **GPIO47** | `I2S_BCK` | I²S Out | Bit Clock (BCLK) condiviso tra `U5` e `U6`. |
| **GPIO48** | `I2S_MIC` | I²S In | Dati seriali I²S dal microfono MEMS `ICS-43434` (`U6`). |

### 3.2 Indirizzi Bus I²C & Pin Expander `TCA9534` (`0x20`)

| Indirizzo I²C (7-bit) | Dispositivo | Rif. | Funzione |
|---|---|---|---|
| **`0x20`** | **TCA9534PWR** | `U2` | I/O Expander 8-bit per segnali di controllo e stato (polling periodico, `INT` non cablato) |
| **`0x36`** | **MAX17048G+T10** | `U3` | Fuel Gauge LiPo 1S (tensione cella, SoC %, allarme batteria scarica) |
| **`0x6A`** | **LSM6DS3TR-C** | `U4` | IMU 6-assi (`SA0` a GND), accelerometro ±2..16g + giroscopio ±125..2000 dps |
| *`0x29`, `0x3C`, `0x40`, ecc.* | *Moduli Esterni* | `H2–H4` | Riservati ai moduli plug-and-play (es. VL53L0X/VL53L1X, PCA9685, sensori colore/linea). **Vietato usare `0x20`, `0x36`, `0x6A`.** |

**Mappa Pin `TCA9534` (`U2`, `0x20`):**

| Pin | Segnale | Direzione | Funzione e Regole Firmware |
|---|---|---|---|
| `P0` | `L_FLT_N` | Input | Flag `nFAULT` driver motore sinistro `U8` (attivo basso: sovracorrente/sovratemperatura). |
| `P1` | `R_FLT_N` | Input | Flag `nFAULT` driver motore destro `U9` (attivo basso). |
| `P2` | `DISP_RST` | Output | Reset hardware display IPS (`H1.7`). Tenere LOW all'avvio e rilasciare secondo sequenza pannello. |
| `P3` | `RUN_REQ` | Output | Richiesta abilitazione trazione (via `R63` → `MOT_EN`). Bloccata in hardware da `Q6` se `EXT` presente. |
| `P4` | `AMP_EN` | Output | Abilitazione amplificatore audio `MAX98357A`. Abilitare **solo dopo** l'inizializzazione I²S (evita pop/rumore ROM su GPIO43). |
| `P5` | `PG_N` | Input | Segnale Power-Good del `BQ25606` (attivo basso, pull-up 10 kΩ). `LOW` = alimentazione 5 V esterna (USB o Dock) presente. |
| `P6–P7` | `NC` | Output (0) | Non instradati; configurare come uscite LOW dopo l'inizializzazione. |

---

## 4. Protezioni Hardware & Sicurezza Scolastica

La piattaforma è progettata per resistere all'uso intensivo da parte di studenti 11–14 anni in ambiente scolastico:

1. **Blocco Hardware Motori durante la Ricarica (`Q6`):** quando il rover è collegato via USB-C o appoggiato sulla dock magnetica (`EXT` = 5 V), il MOSFET `Q6` forza `MOT_EN` a massa, disabilitando fisicamente il boost motori `TPS61088` e i driver `DRV8873`. È impossibile che il robot parta accidentalmente tirando il cavo USB dal banco o staccandosi dalla dock.
2. **Protezione Batteria LiPo & Profilo Termico JEITA:**
   - Cella 1S 3000 mAh **obbligatoriamente dotata di circuito PCM interno** (sovraccarica, sovrascarica, cortocircuito, scarica continua ≥ 10 A) connessa via `CN7` (JST-VH 10 A, cablaggio AWG16).
   - Sensore `NTC 10 kΩ B3435` (`R59`) incollato termicamente alla cella e collegato al pin `TS` del `BQ25606` (`R57` 5,23 kΩ, `R58` 30,1 kΩ): sospende la carica sotto 0 °C e sopra 60 °C, dimezza `ICHG` tra 0–10 °C, riduce la tensione a 4,05 V tra 45–60 °C. Timer di sicurezza fast-charge 10 h.
3. **Protezione Sovratensioni Motore (`D7` + Bulk Caps):** TVS `SMBJ7.0A` (standoff 7 V, clamp ~12 V) + 2×220 µF/16 V (`C76/C77`) assorbono i picchi rigenerativi di frenata/inversione PWM.
4. **Protezione Baie Esterne:** ogni baia magnetica dispone di fusibile autoripristinante **PPTC 500 mA** (`F1..F3`), resistenze serie **100 Ω** su `SDA/SCL/GPIO_ID` (limitazione corrente e smorzamento) e diodi TVS **USBLC6-4SC6** (`D2..D4`) contro scariche ESD al contatto manuale.
5. **Sicurezza Meccanica:** angoli completamente arrotondati (stile pebble, R10–R18 mm), ruote incassate nei passaruota per evitare intrappolamento dita/capelli, nessuna parte in tensione esposta oltre 5 V SELV.

---

## 5. Budget Energetico, Autonomia e Ricarica

### 5.1 Analisi Corrente Pacco Batteria (Worst-Case da Workbook Rev A.1)

Batteria di riferimento: **LiPo 1S 3000 mAh (11,1 Wh nominali), scarica continua 10 A**.

| Scenario Operativo | Tensione Cella | Carico VM (6 V) | Carico Logica (5 V) | Corrente Cella Stimata | Margine su 10 A |
|---|---|---|---|---|---|
| **Idle / Coding Unplugged** (Display + MCU + LED soft) | 3,7 V | 0 A | 0,25 A | **~0,38 A** | +9,62 A |
| **Didattica Tipica** (Marcia normale + sensori + audio) | 3,7 V | 0,80 A | 0,45 A | **~2,13 A** | +7,87 A |
| **Carico Intenso** (Marcia veloce + audio + LED + 1 modulo) | 3,7 V | 1,50 A | 0,90 A | **~4,08 A** | +5,92 A |
| **Picco Doppio Stallo** (2×1,5 A motori + 1,5 A logica, cella piena) | 4,2 V | 3,00 A | 1,50 A | **~6,79 A** | +3,21 A |
| **Worst-Case Estremo** (3,5 A VM + 1,5 A logica, cella scarica) | 3,0 V | 3,50 A | 1,50 A | **~10,62 A** ⚠️ | **−0,62 A** (limitare via FW!) |

> **Vincolo Firmware critico:** sotto 3,3 V di batteria (letto da `MAX17048`), il firmware deve limitare il duty-cycle PWM dei motori e la luminosità dei LED per restare sempre sotto gli **8 A** di picco dalla cella. Inoltre, il rail 5 V (`TPS61023`, ~2 A max) non deve alimentare contemporaneamente 3 moduli a pieno carico da 500 mA insieme all'amplificatore al massimo volume.

### 5.2 Autonomia Stimata & Tempi di Ricarica

- **Autonomia in laboratorio scolastico (uso misto 40% movimento, 60% coding/pausa, consumo medio ~0,9–1,1 A):** **2,5 – 3,2 ore** continue (copre agevolmente 2–3 moduli didattici consecutivi senza ricarica).
- **Autonomia in modalità unplugged / display attivo senza motori (~0,38 A):** **~7 ore**.
- **Ricarica tramite Dock 5 V / 2 A o alimentatore USB-C 5 V / 2 A:**
  - Corrente fast-charge impostata: **`I_CHG = 1,49 A`** (`R56` = 453 Ω).
  - Tempo 0 → 80% (fase CC): **~1 h 40 min**.
  - Tempo 0 → 100% (fase CC + CV fino a terminazione 4,208 V): **~2 h 15 min – 2 h 30 min**.
  - **LED di stato sul bordo posteriore (alimentati da `EXT`, consumo zero a batteria):** `LED5` Rosso = In carica (`CHG_STAT_N` LOW); `LED6` Blu = Ingresso 5 V valido (`PG_N` LOW).
  - *Nota porte PC USB standard:* con sole resistenze `Rd` 5,1 kΩ su CC1/CC2, una porta USB-A/PC da 500 mA attiva il foldback `VINDPM` del `BQ25606` (ricarica lenta ma sicura). Per la ricarica rapida a 1,5 A usare alimentatore 5 V / 2 A o la Dock Magnetica.
