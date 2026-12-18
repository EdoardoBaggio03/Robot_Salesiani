# 04 — BOM & COST OVERVIEW · Robot Salesiani (Rev A.1)

> **Fonti Verificate:** `BOM_ROBOT-SALES_2026-12-18.csv` e `Robot_Salesiani_RevA1_GPIO_BOM.xlsx` (stock LCSC verificato il **2026-12-18 alle 10:22 UTC**).  
> **Totale Scheda Elettronica (PCBA):** **210 componenti montati** (74 righe BOM + 1 DNP `CN6`), costo puro componenti LCSC = **\$38,92** (~€36,00) per singola unità prototipo.

---

## 1. Sintesi BOM Elettronica per Sottosistema (PCBA Rev A.1)

| Sottosistema | Qtà Pezzi | Costo LCSC (USD) | Incidenza % | Componenti Chiave (MPN / LCSC) |
|---|---:|---:|---:|---|
| **01 · Alimentazione & Ricarica** | 21 | **\$10,93** | 28,1% | `U13` BQ25606RGER (`C374063`), `U15` TPS61088RHLR (`C87357`), `L2` XAL7070-102MEC (`C6609502`, \$6,02!), `U16` TPS61023 (`C919459`), `U14` TLV62569 (`C163217`), `D7` SMBJ7.0A (`C224024`), `C76/77` 220µF, `CN7` JST-VH, `SW7` MSK12C02, `R59` NTC 10k |
| **02 · Sensori, I²C & Audio** | 6 | **\$9,73** | 25,0% | `U6` ICS-43434 MEMS Mic (`C5656610`, \$4,29), `U3` MAX17048 (`C2682616`, \$1,93), `U4` LSM6DS3TR-C (`C967633`, \$1,33), `U5` MAX98357A (`C910544`, \$1,26), `U2` TCA9534PWR (`C783615`, \$0,90), `CN1` JST-PH 2p |
| **03 · Trazione & Encoder** | 6 | **\$8,45** | 21,7% | `U8, U9` 2× DRV8873HPWPR (`C2150604`, \$4,15 cad.), `CN2/CN4` JST-PH 2p (`C131337`), `CN3/CN5` JST-PH 4p (`C131334`) |
| **04 · MCU & USB Nativa** | 5 | **\$5,92** | 15,2% | `U1` ESP32-S3-WROOM-1-N16R8 (`C2913202`, \$5,47), `USBC1` TYPE-C-31-M-12 (`C165948`), `D1` USBLC6-2SC6 (`C7519`), `SW1/SW2` TS-1088 |
| **05 · Passivi SMD (R/C 0402–0805)** | 149 | **\$1,68** | 4,3% | 23× `22µF` C0805 (`C45783`), 29× `100nF` C0402 (`C60474`), 25× `10kΩ` R0402 (`C25744`), 14× `100Ω` R0402 (`C25076`), altri R/C di precisione 1% |
| **06 · 3 Baie Modulari** | 12 | **\$1,22** | 3,1% | `H2/H3/H4` Header 1×5 (`C2894928`), `U10/11/12` Jumper VSEL 1×3 (`C18197910`), `F1/F2/F3` PPTC 500 mA (`C75464`), `D2/D3/D4` USBLC6-4SC6 (`C111212`) |
| **07 · HMI (LED, Tasti, Display Header)** | 11 | **\$0,98** | 2,5% | `LED1..4` 4× SK6812MINI-E (`C5149201`), `H1` Header LCD 1×8 (`C5156435`), `SW3..6` 4× TS-1088 (`C720477`), `U7` 74AHCT1G125 (`C20617903`), `Q1` AO3400A |
| **TOTALE PCBA (Solo Componenti LCSC)** | **210** | **\$38,92** | **100%** | *Escluso `CN6` (DNP, solo piazzole ENIG), fabbricazione PCB 2L ENIG e fee assemblaggio JLCPCB* |

> **Nota Ottimizzazione Costi & Supply Chain (PM Insight):**
> - **`L2` (`XAL7070-102MEC`, `C6609502`):** costa \$6,02 (15,5% dell'intera BOM) e aveva solo **116 pezzi** in stock al 2026-12-18. Per lotti ≥ 20 unità conviene valutare un induttore schermato 1 µH ≥ 10 A Isat equivalente (es. serie `MWSA0603` / `SPM6530` / `SRP7050`, ~\$0,40–\$0,80), risparmiando oltre **\$5/scheda**.
> - **`U8/U9` (`DRV8873HPWPR`, `C2150604`):** stock di **374 pezzi** (monitorare prima dell'ordine JLCPCB).

---

## 2. Componenti Meccanici & Off-The-Shelf (Acquisto Separato)

Componenti non inclusi nella PCBA JLCPCB, necessari per assemblare 1 Rover completo + Dock di ricarica:

| Categoria | Componente / Specifica | Qtà / Rover | Stima Costo (EUR) | Note di Approvvigionamento |
|---|---|---:|---:|---|
| **Batteria** | **LiPo 1S 3,7 V 3000 mAh con PCM ≥ 10 A** (es. 104060 / 954565, max 10,5 mm spessore) + cavo AWG16 con connettore **JST-VH 2P** | 1 | €7,50 – €10,00 | Verificare scarica continua ≥ 10 A e protezione PCM integrata |
| **Trazione** | **Motoriduttori DC 6 V (1,5 A stallo) con Encoder Magnetico in Quadratura** (es. Micro Metal N20 6V 200–300 RPM o 20D/GA12-N20 con encoder Hall 7 PPR) + cavi JST-PH 2P & 4P | 2 | €12,00 – €16,00 | Verificare tensione nominale 6 V e rapporto riduzione per ~0,35–0,45 m/s |
| **Ruote & Sterzo** | **Ruote Ø 46 × 15 mm** (cerchio stampato 3D blu/arancio + anello pneumatico silicone/gomma O-ring o ruota Pololu/DFRobot) + **Ruotino pivottante anteriore** (sfera inox Ø 12–16 mm) | 2 + 1 | €3,50 – €5,50 | Cerchi personalizzabili in stampa 3D bicolore |
| **Display IPS** | **Modulo Display IPS a colori SPI 1,69" (240×280) o 2,0" (240×320)** controller `ST7789`, logica 3,3 V, catodo retroilluminazione (`BLK`) accessibile | 1 | €4,50 – €6,50 | Cablaggio 8 pin verso `H1` (3V3, GND, SCK, MOSI, CS, DC, RST, BL_K) |
| **Audio** | **Altoparlante Mini 8 Ω 1–2 W** (Ø 28 mm o ovale 28×18 mm con cassa acustica chiusa) + cavo JST-PH 2P | 1 | €1,50 – €2,50 | Compatibile diretto con `MAX98357A` (`CN1`) |
| **Baie & Dock** | **Connettori Magnetici Pogo-Pin 5P passo 2,54 mm** (3× lato rover) + **2× pogo-pin 3A** per Dock + **Magneti Neodimio N52** (6× Ø6×2 mm baie + 4× Ø8×3 mm dock) | 1 kit | €5,00 – €8,00 | Standardizzare polarità N/S prima dell'incollaggio |
| **Scocca & Viti** | **Stampa 3D PETG/PLA+** (~180 g totali: Bianco opaco, Blu cobalto, Arancione + diffusore traslucido) + **4× inserti a caldo M3×4** + **6× viti M3×10/12** | 1 kit | €4,50 – €7,00 | Costo filamento + consumo macchina in laboratorio |
| **TOTALE MECCANICA & OTS** | — | — | **€38,50 – €55,50** | *Esclusi moduli opzionali (Pinza, Plotter, ToF, Line Follower: ~€5–€12 cad.)* |

### Riepilogo Costo Totale Stimato (1 Rover Completo + Dock)

| Voce di Costo | Lotto Prototipo (5 pz) | Lotto Classe (20 pz) |
|---|---:|---:|
| Componenti PCBA LCSC | ~€36,00 | ~€28,00 (con sostituzione `L2` + sconti volume) |
| Fabbricazione PCB 2L ENIG + Assemblaggio JLCPCB (ammortizzato) | ~€18,00 | ~€8,50 |
| Componenti Meccanici & Off-The-Shelf (Batteria, Motori, Display, ecc.) | ~€47,00 | ~€38,00 |
| **TOTALE STIMATO PER ROVER COMPLETO** | **~€101,00** | **~€74,50** |

---

## 3. Checklist Pre-Produzione (Release Gates Rev A.1)

Estratta e consolidata dal foglio *Release gates* del workbook Rev A.1 prima dell'ordine JLCPCB e del collaudo al banco:

- [x] **Connettività Schema Elettrico:** 211 simboli, 678 terminazioni verificate pin-per-pin, 0 pin aperti, 32 flag NC intenzionali.
- [x] **Verifica Stock LCSC:** tutti i 65 codici LCSC verificati disponibili al 2026-12-18 (verificare nuovamente `L2` e `U8/U9` al momento dell'ordine).
- [ ] **Chiusura Layout PCB & DRC (in corso su KiCad):**
  - Verificare anelli di commutazione stretti per `BQ25606`, `TPS61088` e `TPS61023`.
  - Verificare via termici sotto `U13`, `U15`, `U8`, `U9` e pad esposto `U1`.
  - Verificare coppia differenziale USB-C 90 Ω (`USB_DP/DM`) e keep-out antenna ESP32-S3.
  - Verificare finitura **ENIG** e assenza di pasta saldante su `CN6` (DNP).
- [ ] **Collaudo al Banco — Alimentazione & Carica:**
  - Misurare corrente reale di carica (~1,49 A) e caduta dei diodi `SS54` rispetto a `VINDPM`.
  - Verificare soglie termiche JEITA (0 °C / 10 °C / 45 °C / 60 °C) con la NTC `R59` incollata alla cella scelta.
  - Misurare temperatura di `BQ25606` e comportamento timer 10 h.
  - Misurare corrente di *leakage* a interruttore `SW7` OFF (`TPS61088` mantiene `VM ≈ BAT` senza load-disconnect, verificare assorbimento dei driver in sleep).
- [ ] **Collaudo al Banco — Trazione & Transitori VM:**
  - Verificare stabilità dell'anello di regolazione `TPS61088` con i 440 µF elettrolitici aggiunti (`C76/C77`).
  - Testare doppio stallo (2×1,5 A), frenata PWM e inversione brusca di marcia verificando all'oscilloscopio che `VM` resti sotto la soglia di clamp della TVS `SMBJ7.0A` (~12 V).
- [ ] **Collaudo al Banco — Boost 5 V & Baie:**
  - Test di carico a gradino su `TPS61023` a tensione minima `SYS` con LED, audio e moduli collegati.
  - Verificare intervento hardware di blocco motori (`Q6` → `MOT_EN` = LOW) su collegamento USB-C e su appoggio Dock.
- [ ] **Fit-Check Meccanico (Fusion + Stampa 3D):**
  - Importare STEP della PCB definitiva in Fusion ed eseguire *Interference Analysis*.
  - Testare allineamento magnetico Dock + contatti `CN6` e condotto acustico microfono `ICS-43434`.
