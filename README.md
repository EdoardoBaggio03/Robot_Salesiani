<div align="center">

# 🤖 Robot Salesiani

**Piattaforma Robotica Educativa STEM Modulare ESP32-S3 per la Scuola Secondaria di Primo Grado (11–14 anni)**

[![Hardware Rev](https://img.shields.io/badge/Hardware-Rev%20A.1-1d4ed8?style=for-the-badge)](04_Project_Overview_and_Specs/01_MASTER_SPEC_Robot_Salesiani.md)
[![MCU](https://img.shields.io/badge/MCU-ESP32--S3--N16R8-0f172a?style=for-the-badge&logo=espressif&logoColor=white)](04_Project_Overview_and_Specs/01_MASTER_SPEC_Robot_Salesiani.md)
[![PCB](https://img.shields.io/badge/PCB-KiCad%204--Layer-059669?style=for-the-badge&logo=kicad&logoColor=white)](04_Project_Overview_and_Specs/02_MECHANICAL_SPECS_FOR_FUSION.md)
[![CAD](https://img.shields.io/badge/CAD-Fusion%20360-f97316?style=for-the-badge&logo=autodesk&logoColor=white)](04_Project_Overview_and_Specs/02_MECHANICAL_SPECS_FOR_FUSION.md)
[![Target](https://img.shields.io/badge/Target-STEM%2011--14%20anni-7c3aed?style=for-the-badge)](04_Project_Overview_and_Specs/01_MASTER_SPEC_Robot_Salesiani.md)

<br>

<img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/renders/render_05_complete_kit.jpg" alt="Robot Salesiani — Kit Completo da Laboratorio STEM" width="88%">

<br><br>

[![Apri Dashboard Interattiva](https://img.shields.io/badge/🌐_Apri_la_Dashboard_Interattiva_(GitHub_Pages)-1d4ed8?style=for-the-badge)](https://edoardobaggio03.github.io/Robot_Salesiani/04_Project_Overview_and_Specs/INDEX.html)

*Design industriale compatto a baricentro basso (stile pebble), 3 baie magnetiche pogo-pin plug-and-play, ricarica su dock magnetica 5 V e sicurezza hardware a prova di aula.*

</div>

---

## ⚡ Scheda Rapida in 10 Secondi (Rev A.1)

| Sottosistema | Specifiche Hardware Verificate (Rev A.1) |
|---|---|
| **MCU & Connettività** | **`ESP32-S3-WROOM-1-N16R8`** (Dual-Core LX7 240 MHz, 16 MB Flash, 8 MB Octal PSRAM, Wi-Fi / BLE 5, USB-C nativa programmazione + debug) |
| **Power Tree & Sicurezza** | **`BQ25606`** (carica LiPo 1S 3000 mAh a 1,49 A, Power-Path + NTC JEITA + timer 10 h) → **`TPS61088`** (6 V motori, TVS `SMBJ7.0A` + 440 µF) · **`TPS61023`** (5,06 V logica) · **`TLV62569`** (3,3 V) · **Blocco motori hardware `Q6`** durante carica USB/Dock |
| **Trazione & Odometria** | **`2× DRV8873HPWPR`** (PH/EN con sensing corrente `IPROPI` su ADC) + 2× motoriduttori DC 6 V (1,5 A stallo) con **encoder magnetici in quadratura** su unità `PCNT` |
| **Sensori, Audio & HMI** | **`LSM6DS3TR-C`** (IMU 6-assi), **`MAX17048`** (Fuel Gauge), **`TCA9534`** (Expander I²C), **Display IPS a colori SPI**, barra **4× `SK6812mini-012` / `SK6812MINI-E`**, 4 tasti a croce (`FWD`, `LEFT`, `RIGHT`, `OK`), **`MAX98357A`** (3 W) + **`ICS-43434`** (Mic MEMS I²S per Edge AI vocale) |
| **Ecosistema Modulare** | **3 Baie Magnetiche 5-pin** (`Front`, `Top`, `Bottom`) — pinout `GND · VCC (3,3/5 V) · SDA · SCL · GPIO_ID` con PPTC 500 mA, TVS ESD, polarizzazione N/S anti-inversione e autoriconoscimento hardware |
| **Dimensioni & Meccanica** | Rover **`124 × 116 × 54 mm`** (ruote Ø 46 mm incassate, luce da terra 7,0 mm) · PCB **`95,0 × 84,0 mm` 4 strati** (angoli R11, intagli passaruota 9 × 34 mm, 4 fori M3 passo `83,4 × 64,0 mm`) |
| **Costo Stimato** | **\$38,92** solo componenti PCBA LCSC (~€36,00, 210 parti) · **~€74 – €101** per rover completo con batteria, motori, display, scocca 3D e dock |

---

## 🖼️ Galleria Visuale & Prospetti Industriali

<table>
  <tr>
    <td width="50%" align="center">
      <img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/renders/render_01_front_ortho.jpg" alt="Vista Ortogonale Frontale" width="100%">
      <br><b>Vista Frontale</b> — Muso pulito bianco opaco, filetto arancione e Baia Magnetica Frontale 5P
    </td>
    <td width="50%" align="center">
      <img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/renders/render_02_rear_ortho.jpg" alt="Vista Ortogonale Posteriore" width="100%">
      <br><b>Vista Posteriore</b> — USB-C nativa, switch <code>MSK12C02</code>, LED carica R/B e Top Bay
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/renders/render_04_cutaway_it.jpg" alt="Esploso Interno in Italiano" width="100%">
      <br><b>Esploso Interno</b> — Impilamento Scocca HMI, PCB ESP32-S3, LiPo 1S 3000 mAh e Motori 6 V
    </td>
    <td width="50%" align="center">
      <img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/renders/render_03_bottom_ortho.jpg" alt="Vista Ortogonale Inferiore" width="100%">
      <br><b>Vista Inferiore</b> — Pad dorati ENIG Dock 5 V (<code>CN6</code>), Bottom Bay 5P, ruotino e 4 viti M3
    </td>
  </tr>
</table>

---

## 📐 Schema a Blocchi & Tavole Tecniche Vettoriali (SVG)

<div align="center">
  <a href="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/04_Schema_Blocchi_RevA1.svg">
    <img src="04_Project_Overview_and_Specs/05_Visuals_and_Drawings/04_Schema_Blocchi_RevA1.svg" alt="Schema a Blocchi Elettronico Rev A.1" width="96%">
  </a>
</div>

| Tavola Vettoriale (SVG) | Descrizione |
|---|---|
| [01_Vista_Alto_Quotata.svg](04_Project_Overview_and_Specs/05_Visuals_and_Drawings/01_Vista_Alto_Quotata.svg) | Vista ortogonale dall'alto (124 × 116 mm) con sovrapposizione PCB 95 × 84 mm, HMI centrato e keep-out antenna |
| [02_Vista_Laterale_Stackup_Z.svg](04_Project_Overview_and_Specs/05_Visuals_and_Drawings/02_Vista_Laterale_Stackup_Z.svg) | Sezione laterale completa con impilamento verticale asse Z (`0,0 → 54,0 mm`) e ponte contatti `CN6` |
| [03_Vista_Frontale_Posteriore.svg](04_Project_Overview_and_Specs/05_Visuals_and_Drawings/03_Vista_Frontale_Posteriore.svg) | Prospetti frontale e posteriore quotati con dettagli Baia 5P anti-inversione e aperture USB-C/Switch |
| [04_Schema_Blocchi_RevA1.svg](04_Project_Overview_and_Specs/05_Visuals_and_Drawings/04_Schema_Blocchi_RevA1.svg) | Schema a blocchi completo Rev A.1 e Power Tree |

---

## 📁 Mappa della Repository

```text
Robot_Salesiani/
├── README.md                                  # Questa panoramica di progetto
├── 04_Project_Overview_and_Specs/             # Documentazione completa, specifiche CAD, SVG, render & dashboard
│   ├── INDEX.html                             # Dashboard tecnica navigabile (offline & GitHub Pages)
│   ├── 01_MASTER_SPEC_Robot_Salesiani.md      # Specifica master: STEM, architettura Rev A.1, GPIO, I²C, power budget
│   ├── 02_MECHANICAL_SPECS_FOR_FUSION.md      # Specifiche meccaniche, stackup Z e quote PCB 4 strati per Fusion 360
│   ├── 03_MODULAR_BAYS_STANDARD.md            # Standard magnetico 5-pin, resistori GPIO_ID, 4 moduli & Dock 5 V
│   ├── 04_BOM_AND_COST_OVERVIEW.md            # Analisi BOM LCSC per sottosistema, parti OTS e Release Gates
│   ├── 05_Visuals_and_Drawings/               # 4 Tavole ortografiche SVG + 5 render industriali ad alta risoluzione
│   └── Reference_Renders/                     # Concept estetici iniziali di riferimento
├── Robot_Salesiani/                           # Progetto KiCad 9 (schematici gerarchici + PCB 4 strati in routing)
└── Untitled project/                          # Esportazione EasyEDA Rev A.1 (schematico PDF/SVG, BOM CSV/XLSX, netlist)
```

> **Link diretti documentazione sorgente:** [Master Spec](04_Project_Overview_and_Specs/01_MASTER_SPEC_Robot_Salesiani.md) · [Specifiche Fusion 360](04_Project_Overview_and_Specs/02_MECHANICAL_SPECS_FOR_FUSION.md) · [Standard Baie Modulari](04_Project_Overview_and_Specs/03_MODULAR_BAYS_STANDARD.md) · [BOM & Costi](04_Project_Overview_and_Specs/04_BOM_AND_COST_OVERVIEW.md) · [README Schematico Rev A.1](Untitled%20project/03_Documentation/README_Robot_Salesiani_RevA1.md)

---

## 🗺️ Roadmap & Stato di Avanzamento

- [x] **Schema Elettrico Rev A.1** — Completo e verificato pin-per-pin (211 simboli, 678 terminazioni, 0 errori ERC, stock LCSC verificato).
- [x] **Importazione & Struttura KiCad** — Schematici gerarchici (5 fogli), librerie LCSC e geometria PCB definitiva (`95 × 84 mm`, 4 fori M3, angoli R11, intagli passaruota).
- [x] **Specifiche Master, Meccaniche, Tavole SVG & Render** — Pacchetto completo pronto per Fusion 360 e dashboard interattiva.
- [ ] **Routing PCB 4 Strati & Produzione JLCPCB** *(in corso)* — Completamento routing 4 strati, DRC finale, esportazione Gerber / BOM / CPL e ordine prototipi PCBA ENIG.
- [ ] **Modellazione Scocca & Moduli (Autodesk Fusion 360)** — Importazione STEP della PCB, modellazione scocca pebble + Dock Magnetica + primi 4 moduli, stampa 3D fit-check.
- [ ] **Firmware Base & Ambiente Didattico** — Bring-up hardware (power-path, PID encoder, IMU, display IPS, audio I²S, coding unplugged a 4 tasti e blocchi visuali).
