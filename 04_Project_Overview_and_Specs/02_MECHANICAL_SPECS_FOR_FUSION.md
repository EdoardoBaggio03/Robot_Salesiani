# 02 — SPECIFICHE MECCANICHE PER AUTODESK FUSION (Rev A.1)

> **Documento di Riferimento CAD / Stampa 3D** — Geometria esterna, impilamento asse Z (*stackup*), quote PCB reali e finestre scocca per la modellazione parametrica in **Autodesk Fusion**.  
> **Origine Coordinate PCB:** estratte in sola lettura dal file `Robot_Salesiani.kicad_pcb` (PCB `95,00 × 84,00 mm`, origine locale `(0, 0)` in alto a sinistra sul bordo anteriore; `+X` verso destra, `+Y` verso il retro, `+Z` verso l'alto).

---

## 1. Dimensioni Esterne Target & Ergonomia (Stile Pebble)

Il design industriale approvato prevede un rover compatto, basso e arrotondato, facilmente impugnabile con una mano da uno studente di 11–14 anni e stabile anche con il modulo porta-penna montato sulla baia superiore.

| Parametro Meccanico | Valore Target | Tolleranza / Note |
|---|---|---|
| **Lunghezza totale (`L`, asse Y)** | **124,0 mm** | Include paraurti anteriore con baia frontale incassata e bordo posteriore USB-C |
| **Larghezza totale (`W`, asse X)** | **116,0 mm** | Include passaruota arrotondati e ruote semincassate |
| **Altezza totale (`H`, asse Z)** | **54,0 mm** | Dal piano di appoggio alla sommità della cupola bianco opaco (baricentro basso) |
| **Diametro Ruote Motrici** | **Ø 46,0 mm** (larghezza 14–16 mm) | Pneumatico in gomma/silicone antiscivolo + cerchio blu cobalto 5 razze con anello arancione |
| **Carreggiata (*Track Width*)** | **98,0 mm** | Distanza tra i piani medi delle due ruote motrici (ottima stabilità in curva) |
| **Passo (*Wheelbase*)** | **64,0 mm** | Distanza asse Y tra asse ruote motrici (posteriore-centrale) e sfera/ruotino pivottante anteriore |
| **Luce da terra (*Ground Clearance*)** | **7,0 mm** | Sufficiente per fogli, nastro isolante da line-follower e piccole irregolarità dei banchi, pur garantendo aggancio affidabile sui pogo-pin della Dock Magnetica |
| **Peso stimato in ordine di marcia** | **320 – 360 g** | Batteria (~55 g) + 2 motoriduttori (~60 g) + PCB (~35 g) + scocca/viti/ruote (~180 g) |

### Design & Finiture (Colorway Approvato)
- **Scocca Superiore:** Bianco opaco (*Matte White*, PETG / PLA+ / ABS in prototipazione; PC-ABS in serie), raccordi esterni `R14–R18 mm` sugli spigoli laterali e `R10–R12 mm` sul perimetro in pianta.
- **Guscio Inferiore:** Blu Cobalto (*Cobalt Blue*, RAL 5002 / `#1D4ED8`).
- **Filetto di Separazione (*Parting Line Accent*):** Anello/bordino arancione (*Safety Orange*, `#F97316`, spessore visibile 2,5 mm) lungo la linea di giunzione tra guscio inferiore e scocca superiore, ripreso sulle cornici delle baie magnetiche e sul cerchio ruota.

---

## 2. Regole di Progettazione per Stampa 3D (FDM / SLA)

| Parametro DFM | Valore Consigliato | Note Applicative |
|---|---|---|
| **Spessore pareti principali** | **2,2 mm** (range 2,0 – 2,5 mm) | 5 perimetri con ugello 0,4 mm; ottima resistenza agli urti in classe |
| **Nervature di rinforzo interne** | **1,4 mm** | Raccordate alla base con fillet `R1,5 mm` (evita segni di ritiro/warp) |
| **Gioco accoppiamento gusci (X/Y)** | **0,25 mm** per lato | Battuta maschio-femmina (*lip & groove*) alta 2,5 mm per centraggio rapido |
| **Gioco fori passanti viti M3** | **Ø 3,4 mm** (libero) | Sede testa vite svasata o cilindrica incassata dal lato inferiore |
| **Inserti filettati a caldo M3** | **Foro Ø 4,0 mm × prof. 5,5 mm** | Per inserti in ottone M3×4 mm (OD 4,6 mm) sulle 4 colonnine di chiusura e fissaggio PCB |
| **Tolleranza sedi magneti al neodimio** | **+0,15 mm** sul diametro | Es. magnete Ø 6,0 × 2,0 mm → sede Ø 6,15 × prof. 2,15 mm (incollaggio epossidico o press-fit) |
| **Tolleranza finestre connettori** | **+0,40 mm** per lato | Compensa tolleranze PCBA e ritiro materiale |

---

## 3. Impilamento Verticale (Stackup Asse Z)

Quota `Z = 0,0 mm` = **piano di appoggio del banco** (punto di tangenza inferiore delle ruote).

| Quota Z (mm) | Spessore (mm) | Strato / Componente | Note Meccaniche |
|---|---|---|---|
| **0,0 → 7,0** | 7,0 | **Luce da terra (*Ground Clearance*)** | Solo pneumatici (Ø 46 mm, centro asse a `Z = 23,0 mm`) e ruotino pivottante anteriore (Ø 14–16 mm) toccano il piano. |
| **7,0 → 9,2** | 2,2 | **Fondo Guscio Inferiore (Blu Cobalto)** | Contiene finestra per pad di ricarica `CN6` (o pogo-pin passanti), finestra Baia Inferiore (Line Follower) e sedi magneti di allineamento Dock. |
| **9,2 → 29,2** | 20,0 | **Vano Inferiore (Batteria + Motoriduttori)** | **Batteria LiPo 1S 3000 mAh** (es. 104060 o 954565, spessore max **10,5 mm**, adagiata sul fondo in culla dedicata da `Z = 9,2` a `19,7 mm` con pad in schiuma EVA 1,5 mm + NTC incollata sopra). **Motoriduttori DC 6 V** (N20 o micro-gearbox Ø 16–20 mm con encoder posteriore) collocati ai lati lungo l'asse `Z = 23,0 mm` (ingombro verticale `Z = 13,0 → 33,0 mm`, ma lateralmente esterni agli intagli PCB o sotto le ali). |
| **29,2 → 31,2** | 2,0 | **Luce di Sicurezza / Colonnine M3** | 4 colonnine M3 che portano il piano di appoggio PCB a **`Z = 31,2 mm`**. Garantisce almeno 10 mm liberi sopra la batteria per il passaggio dei cavi JST-VH/PH e i pin through-hole inferiori (max sporgenza 2,0 mm). |
| **31,2 → 32,8** | 1,6 | **PCB Principale Rev A.1 (FR-4, 4 strati)** | Dimensioni **95,0 × 84,0 mm** (angoli `R11 mm`, intagli passaruota laterali `9,0 × 34,0 mm`), 4 fori M3 (`MH1..MH4`) con passo **83,4 × 64,0 mm**. Assemblaggio componenti su lato **Top** (`Z = 32,8+`); lato **Bottom** solo pad ENIG `CN6` (con prolunga/ponte pogo verso il fondo scocca a `Z = 7,0 mm`). |
| **32,8 → 42,8** | 10,0 | **Componenti Top PCB & Elettronica HMI** | Altezza max componenti SMD: induttore `L2` (7,0 mm), condensatori `C76/C77` (7,0 mm), connettori JST-PH/VH (6,0–8,5 mm), header display `H1`. |
| **42,8 → 51,5** | 8,7 | **Gruppo HMI Superiore (Display + Tasti + Diffusore LED)** | Modulo **Display IPS a colori** (es. 1,69" / 2,0" ST7789 SPI, montato su distanziali o direttamente nel telaio scocca superiore, faccia vetro a filo a `Z = 51,8 mm`). **4 keycap ergonomici** (`FWD`, `LEFT`, `RIGHT`, `OK`) con stelo guida che attua gli switch `SW3..SW6` (`TS-1088`). **Barra diffusore** in policarbonato/PLA traslucido opalino sopra `LED1..LED4`. |
| **51,5 → 54,0** | 2,5 | **Scocca Superiore (Bianco Opaco)** | Cupola superiore arrotondata, bordo display a filo, sede incassata per la **Top Bay** magnetica sul dorso posteriore. |

> **Nota critica su `CN6` (Pad Dock Magnetica):** nella Rev A.1, `CN6` è posizionato sul lato Bottom della PCB a `(X = 47,50, Y = 58,00 mm)` in coordinate PCB locali. Poiché tra la PCB (`Z = 31,2 mm`) e il fondo scocca (`Z = 7,0 mm`) ci sono ~24 mm occupati dalla batteria, in Fusion occorre prevedere un **piccolo adattatore PCB passivo o 2 contatti a molla/ottone passanti** dal fondo del guscio inferiore fino a `CN6` (saldati o con connettore a 2 pin verso i pad `CN6`), mantenendo la finestra esterna sul fondo scocca perfettamente a filo a `Z = 7,0 mm`!

---

## 4. Quote Esatte PCB & Posizione Componenti Critici

Coordinate estratte dal layout KiCad Rev A.1 (riferite all'angolo anteriore-sinistro della PCB `95,0 × 84,0 mm` = `(0, 0)`):

### 4.1 Fori di Fissaggio M3 (`Ø 3,2 mm`, testa vite Ø 6,0 mm keep-out)

Geometria PCB definitiva **4 strati** (`95,0 × 84,0 mm`, angoli arrotondati **R11,0 mm**, intagli passaruota laterali **9,0 × 34,0 mm**):

| Rif. | Coord. KiCad (X, Y mm) | Posizione Locale X (mm) | Posizione Locale Y (mm) | Note |
|---|---|---|---|---|
| `MH1` (Anteriore SX) | `(105,80 ; 110,00)` | `5,80` | `10,00` | Passo X = **83,40 mm** |
| `MH2` (Anteriore DX) | `(189,20 ; 110,00)` | `89,20` | `10,00` | Passo Y = **64,00 mm** |
| `MH3` (Posteriore SX) | `(105,80 ; 174,00)` | `5,80` | `74,00` | Simmetria perfetta rispetto all'asse centrale `X = 47,50 mm` |
| `MH4` (Posteriore DX) | `(189,20 ; 174,00)` | `89,20` | `74,00` | Consigliati 4 inserti a caldo M3 sul guscio inferiore |

### 4.2 Posizione Elementi Interfaccia Utente e Connettori (per Aperture Scocca)

| Elemento | Rif. PCB | X locale (mm) | Y locale (mm) | Apertura / Interfaccia nella Scocca |
|---|---|---|---|---|
| **USB-C (Ricarica + Dati)** | `USBC1` | `18,50` | `79,30` (bordo post. `84,0`) | Finestra posteriore **11,0 × 5,2 mm** (raccordo R2,0), incasso max 1,8 mm per compatibilità con cavi USB-C scolastici robusti. |
| **Interruttore Principale** | `SW7` | `31,50` | `80,34` (bordo post. `84,0`) | Asola posteriore **9,5 × 4,0 mm** per cursore `MSK12C02` (o slitta esterna riportata). |
| **LED Stato Carica (R / B)** | `LED5` / `LED6` | `39,50` / `43,20` | `82,00` | 2 micro-guide luce (*light-pipes*) Ø 2,0 mm sul bordo posteriore accanto allo switch. |
| **Barra 4× LED RGB** | `LED1..4` | `31,0 / 42,0 / 53,0 / 64,0` | `29,50` | Finestra diffusore opalino **44,0 × 6,5 mm** centrata a `X = 47,50 mm`, con 3 setti opachi interni per evitare *light-bleed* tra i 4 LED. |
| **Display IPS (Header `H1`)** | `H1` | `38,61` | `35,00` | Finestra display sulla scocca superiore centrata a `X = 47,50 mm` (area visibile tipica 1,69" / 2,0": ~36 × 28 mm), vetri protettivi a filo. |
| **4 Pulsanti a Croce** | `SW3` (FWD)<br>`SW4` (LEFT)<br>`SW5` (RIGHT)<br>`SW6` (OK) | `47,50`<br>`39,50`<br>`55,50`<br>`47,50` | `48,50`<br>`55,00`<br>`55,00`<br>`61,50` | 4 keycap in plastica morbida/PETG con gioco 0,3 mm nella mascherina superiore, centrati esattamente su `X = 47,50 mm` (croce 16,0 × 13,0 mm). |
| **Microfono MEMS (Bottom-Port)** | `U6` (`ICS-43434`) | `14,00` | `14,50` | **Attenzione acustica:** `ICS-43434` è un microfono *bottom-port* (foro acustico passante attraverso la PCB). Prevedere un condotto acustico sigillato con guarnizione in schiuma (o foro Ø 2,5 mm dedicato) isolato dal vano motori. |
| **Antenna ESP32-S3** | `U1` | `33,00` | `0,0 → 10,0` (bordo ant.) | **Keep-out metallico assoluto:** nessun inserto metallico, vite o magnete entro 15 mm dall'antenna PCB sul lato anteriore! |
| **Baia Frontale (Header `H2`)** | `H2` | `65,92` | `2,60` | Cablaggio interno corto (5 fili) verso lo slot pogo magnetico centrato sul muso anteriore (`X = 47,50 mm`). |
| **Baia Superiore (Header `H3`)** | `H3` | `70,92` | `81,10` | Cablaggio interno verso lo slot pogo magnetico centrato sul dorso superiore (`Top Bay`). |
| **Baia Inferiore (Header `H4`)** | `H4` | `64,50` | `41,42` | Cablaggio interno verso lo slot pogo magnetico sotto il guscio anteriore-centrale (`Bottom Bay`). |
| **Pad Dock 5 V** | `CN6` (Bottom) | `47,50` | `58,00` | Centrato sull'asse X del rover; collegato ai 2 contatti esterni ENIG/ottone sul fondo scocca. |

---

## 5. Note di Modellazione Parametrica per Autodesk Fusion

1. **Master Sketch Unico:** creare un *Master Sketch* sul piano XY centrato sull'origine del rover (`X = 0` corrisponde a `X_PCB = 47,50 mm`), parametrizzando `L_rover = 124 mm`, `W_rover = 116 mm`, `H_rover = 54 mm`, `Wall_t = 2.2 mm`, `Wheel_D = 46 mm`.
2. **Importazione STEP della PCB:** non appena completato il routing in KiCad, esportare `Robot_Salesiani.step` e posizionarlo come componente vincolato (*Rigid Joint*) sulle 4 colonnine M3 a `Z = 31,2 mm` per verificare eventuali interferenze (*Interference Analysis*) prima della stampa.
3. **Passaruota & Motore:** prevedere un gioco radiale di almeno **3,0 mm** tra il pneumatico (Ø 46 mm) e l'arco del passaruota (Ø 52 mm) per evitare sfregamenti con polvere o piccole deformazioni.
4. **Accessibilità Manutenzione:** 4 viti M3 accessibili dal basso aprono la scocca superiore in meno di 30 secondi per la sostituzione batteria o la regolazione dei 3 jumper `U10/U11/U12` (selezione 3,3 V / 5 V delle baie).
