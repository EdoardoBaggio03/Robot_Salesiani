# 03 — STANDARD BAIE MODULARI MAGNETICHE & DOCK DI RICARICA (Rev A.1)

> **Specifica Meccanica ed Elettrica dell'Ecosistema Modulare** — Standard unico a **5 pin pogo-pin magnetici** per le 3 baie del rover (`Front Bay`, `Top Bay`, `Bottom Bay`) e specifica della **Dock Magnetica di Ricarica 5 V**.

---

## 1. Interfaccia Elettrica Standard a 5 Pin (Identica su Tutte le 3 Baie)

Sulla scheda principale Rev A.1, tutte e tre le baie (`H2` Front, `H3` Top/Rear, `H4` Bottom — header 1×5 passo 2,54 mm `PZ254-1-05-Z-8.5`, LCSC `C2894928`) condividono **esattamente lo stesso pinout** e le stesse protezioni hardware:

| Pin | Segnale | Direzione | Livello / Limiti | Protezione a Bordo (Rev A.1) |
|---|---|---|---|---|
| **1** | **`GND`** | Power | 0 V (riferimento comune) | Piano di massa diretto |
| **2** | **`VCC`** | Power Out | **3,3 V** oppure **5,0 V** (selezionato da jumper `U10/U11/U12`) | Fusibile autoripristinante **PPTC 500 mA** (`F1/F2/F3`, `MF-NSMF050-2`) |
| **3** | **`SDA`** | I²C Bidir | Logica **3,3 V** (pull-up principale 4,7 kΩ su PCB) | Resistenza serie **100 Ω** + ESD **USBLC6-4SC6** (`D2/D3/D4`) |
| **4** | **`SCL`** | I²C Bidir | Logica **3,3 V** (pull-up principale 4,7 kΩ su PCB) | Resistenza serie **100 Ω** + ESD **USBLC6-4SC6** (`D2/D3/D4`) |
| **5** | **`GPIO_ID`** | ADC / PWM | Logica **3,3 V** (`GPIO6` Front, `GPIO7` Top, `GPIO8` Bottom) | Resistenza serie **100 Ω** + pull-up interno/esterno + ESD **USBLC6-4SC6** |

### Regole Elettriche Obbligatorie per i Moduli
1. **Livelli Logici Sempre a 3,3 V:** anche quando una baia viene configurata a **5 V** tramite jumper (`U10/U11/U12` pos. 2–3, es. per micro-servo su Pinza o Porta-Penna), i segnali `SDA`, `SCL` e `GPIO_ID` restano rigorosamente a **3,3 V**. È vietato applicare 5 V su pin 3, 4 o 5!
2. **Budget di Corrente 5 V:** il boost logica `TPS61023` eroga fino a ~2 A totali condivisi con buck 3,3 V, LED e audio. Un singolo modulo non deve superare **400 mA continui** (limite intervento PPTC = 500 mA). Evitare di collegare contemporaneamente 3 moduli ad alto assorbimento su 5 V.
3. **Indirizzi I²C Riservati:** i moduli **NON** possono utilizzare gli indirizzi `0x20` (`TCA9534`), `0x36` (`MAX17048`) e `0x6A` (`LSM6DS3TR-C`).

---

## 2. Interfaccia Meccanica & Polarizzazione Anti-Inversione

Ogni baia sul corpo del rover adotta un **connettore magnetico pogo-pin 5P passo 2,54 mm** (es. serie pogo magnetici 5-pin con flangia a 2 magneti laterali oppure modulo custom con 2 magneti al neodimio **Ø 6,0 × 2,0 mm N52**).

### Doppia Protezione Anti-Inversione (A Prova di Studente)
1. **Polarizzazione Magnetica (Repulsione se invertito):**
   - Sul **Rover (Lato Femmina / Piazzole o Pogo incassati):** Magnete Sinistro (lato Pin 1 `GND`) = **Polo NORD (N)** verso l'esterno; Magnete Destro (lato Pin 5 `GPIO_ID`) = **Polo SUD (S)** verso l'esterno.
   - Sul **Modulo (Lato Maschio):** Magnete Sinistro = **Polo SUD (S)**; Magnete Destro = **Polo NORD (N)**.
   - *Risultato:* se uno studente prova ad agganciare il modulo al contrario, i magneti si **respingono fisicamente** prima che i contatti si tocchino!
2. **Chiave Meccanica Asimmetrica (*Keying*):**
   - Cornice incassata (bordo arancione, profondità 2,5 mm) con **smusso/tacca asimmetrica** sul lato Pin 1 (`GND`) di 2,5 × 45° e profilo arrotondato sul lato Pin 5.
   - **Passo magneti:** interasse **24,0 mm** centrato rispetto al Pin 3 (`SDA`), forza di ritenzione target **3,5 – 5,0 N** (sufficiente a reggere pinza o porta-penna senza staccarsi durante gli urti, ma sganciabile in sicurezza senza rompere la scocca).

---

## 3. Protocollo di Autoriconoscimento (`GPIO_ID`)

Al boot (e periodicamente ogni 500 ms), l'ESP32-S3 legge la tensione analogica su `GPIO6` (`ID_FRONT`), `GPIO7` (`ID_TOP`) e `GPIO8` (`ID_BOTTOM`) tramite ADC1 (con pull-up da **10 kΩ** verso 3,3 V a bordo del rover).

Ogni modulo passivo o I²C collega tra Pin 5 (`GPIO_ID`) e Pin 1 (`GND`) una **resistenza di identificazione `R_ID` (tolleranza 1%)**. I moduli che necessitano del segnale PWM su Pin 5 (es. micro-servo) usano un resistore ad alta impedenza o un'identificazione I²C dedicata, oppure il firmware commuta il pin da ADC a PWM dopo il riconoscimento iniziale.

| Codice Modulo | Modulo | `R_ID` verso GND (1%) | Tensione Attesa su `GPIO_ID` (con pull-up 10 kΩ) | Finestra ADC Firmware | Alimentazione Baia |
|---|---|---|---|---|---|
| **ID 00** | *Nessun modulo collegato* | Aperto (∞) | **3,30 V** | > 3,05 V | — |
| **ID 01** | **Pinza Frontale Motorizzata** (Micro-servo) | **1,0 kΩ** | **0,30 V** | 0,15 – 0,48 V | **5 V** (jumper 2–3) |
| **ID 02** | **Porta-Penna Plotter Verticale** (Micro-servo) | **2,2 kΩ** | **0,59 V** | 0,48 – 0,78 V | **5 V** (jumper 2–3) |
| **ID 03** | **Sensore Distanza ToF / Ultrasuoni** (`VL53L1X` / `RCWL-1601`) | **4,7 kΩ** | **1,05 V** | 0,85 – 1,25 V | **3,3 V** (jumper 1–2) |
| **ID 04** | **Line Follower 5-ch + Colore** (I²C `0x38` / `0x29`) | **10,0 kΩ** | **1,65 V** | 1,45 – 1,85 V | **3,3 V** (jumper 1–2) |
| **ID 05** | **Torretta LiDAR / Scanner ToF** (I²C `0x29` + servo) | **22,0 kΩ** | **2,27 V** | 2,05 – 2,48 V | **5 V** (jumper 2–3) |
| **ID 06** | **Modulo LED Matrix / Espansione Custom Studenti** | **47,0 kΩ** | **2,72 V** | 2,52 – 2,95 V | 3,3 V / 5 V |

> **Nota Servo + ID:** per i moduli `ID 01` e `ID 02` che pilotano un micro-servo SG90/MG90S direttamente via PWM su `GPIO_ID`, il resistore `R_ID` (1,0 kΩ o 2,2 kΩ) è posto in parallelo all'ingresso segnale del servo (alta impedenza > 50 kΩ): al boot il pin viene letto in ADC per 10 ms per riconoscere il modulo, poi riconfigurato in uscita PWM 50 Hz (l'assorbimento sul resistore 1 kΩ durante l'impulso 1–2 ms è trascurabile, < 3,3 mA di picco, 0,3 mA medi).

---

## 4. Schede Sintetiche dei Primi 4 Moduli

### Modulo 1 — Pinza Frontale Motorizzata (`Front Bay`, ID 01)
- **Funzione didattica:** raccolta e trasporto di piccoli oggetti (cubetti, tappi, palline da ping-pong) in sfide di logistica autonoma.
- **Hardware:** micro-servo 9g a ingranaggi metallici (es. `MG90S`, alimentazione 5 V, picco < 400 mA con limitazione software di corsa per evitare stallo) + meccanismo a doppia ganascia stampato in 3D + `R_ID = 1,0 kΩ`.
- **Controllo:** segnale PWM 50 Hz su `GPIO6` (`ID_FRONT`).

### Modulo 2 — Porta-Penna Plotter Verticale (`Top Bay`, ID 02)
- **Funzione didattica:** geometria tartaruga (*Logo / Turtle Graphics*), disegno di poligoni regolari, spirali e grafici su fogli A3/A4 sfruttando la precisione degli encoder in quadratura.
- **Hardware:** micro-servo 9g con camma/cremagliera di sollevamento verticale (corsa 8 mm, *Pen Up / Pen Down*) + collare elastico universale per pennarelli Ø 8–12 mm (es. tratto-pen, evidenziatori) posizionato **il più vicino possibile all'asse delle ruote motrici** per rotazioni sul posto senza archi parassiti + `R_ID = 2,2 kΩ`.
- **Controllo:** segnale PWM 50 Hz su `GPIO7` (`ID_TOP`).

### Modulo 3 — Sensore Distanza ToF / Ultrasuoni (`Front Bay` o `Top Bay`, ID 03)
- **Funzione didattica:** evitamento ostacoli, mappatura 1D, misura di velocità/distanza in fisica STEM.
- **Hardware:** sensore laser Time-of-Flight `VL53L1X` (range 4 cm – 4 m, I²C `0x29`, 3,3 V, < 25 mA) **oppure** modulo ultrasuoni I²C compatto a 3,3 V + `R_ID = 4,7 kΩ`.
- **Controllo:** bus I²C (`SDA/SCL`), lettura continua fino a 50 Hz.

### Modulo 4 — Line Follower Inferiore (`Bottom Bay`, ID 04)
- **Funzione didattica:** inseguimento linea con controllo PID, riconoscimento incroci/codici a barre a terra e sfide di robotica competitiva.
- **Hardware:** array di 5 sensori ottici riflettivi IR (`TCRT5000` / `ITR8307`) gestiti da un piccolo expander I²C (`PCF8574` @ `0x38` o ADC `ADS7830` @ `0x48`) + eventuale sensore colore RGB `TCS34725` (`0x29`), distanza ideale dal pavimento 4–6 mm (perfettamente compatibile con la luce da terra di 7,0 mm) + `R_ID = 10,0 kΩ`.
- **Controllo:** bus I²C (`SDA/SCL`), 3,3 V, < 60 mA.

---

## 5. Specifica della Dock Magnetica di Ricarica (`CN6`)

La dock trasforma la gestione di una classe da 15–20 robot in un gesto da 1 secondo ("appoggia e dimentica"), eliminando l'usura quotidiana della porta USB-C.

- **Alimentazione ingresso Dock:** connettore USB-C posteriore alimentato da adattatore **5 V / 2 A** (o hub multi-porta da banco per carrello ricarica classe).
- **Contatti sulla Dock:** coppia di **pogo-pin ad alta corrente (≥ 3 A, placcatura oro)** con corsa 2,5 mm, sporgenti al centro della base.
- **Contatti sul Rover (`CN6`):** 2 piazzole piane con finitura **ENIG** (oro chimico) o dischi in ottone nichelato/dorato a filo del fondo scocca (`Z = 7,0 mm`), collegati a `CN6` (Pin 1 `DOCK5` → diodi `SS54` `D9/D10` → `EXT`; Pin 2 `GND`).
- **Auto-allineamento Magnetico:** 2 magneti al neodimio Ø 8 × 3 mm nella base della dock + 2 controparti nel fondo del rover (polarità asimmetrica anti-inversione) + profilo a culla sagomato per le ruote che guida automaticamente il rover in posizione esatta.
- **Sicurezza intrinseca:** appena i pogo-pin toccano `CN6`, la linea `EXT` sale a ~4,7 V:
  1. Il MOSFET `Q6` **disabilita immediatamente i motori** (`MOT_EN` = LOW).
  2. Il `BQ25606` avvia la carica a **1,49 A** (LED rosso `LED5` acceso, LED blu `LED6` acceso).
  3. L'ESP32-S3 rileva `PG_N` = LOW su `TCA9534 P5` e mostra la schermata **"IN CARICA — XX%"** sul display IPS con la percentuale reale letta dal `MAX17048`.
