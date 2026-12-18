# 05 — Indice Tavole Tecniche SVG, Render Industriali & Prompt Reference

Questa cartella raccoglie tutti gli asset visivi coerenti con il design approvato (**rover compatto stile pebble, Bianco Opaco / Blu Cobalto / Arancione**) e con l'hardware verificato **Rev A.1**.

---

## 1. Tavole Tecniche Ortografiche Vettoriali (SVG — Pronte per Browser & Autodesk Fusion)

| File | Contenuto | Uso Principale |
|---|---|---|
| `01_Vista_Alto_Quotata.svg` | Vista ortogonale dall'alto (124 × 116 mm) con sovrapposizione PCB 95 × 84 mm, fori M3 (82 × 71 mm), HMI centrato, ruote incassate e keep-out antenna | Riferimento Master Sketch XY in Fusion |
| `02_Vista_Laterale_Stackup_Z.svg` | Sezione longitudinale con impilamento verticale asse Z completo (da `Z = 0,0` a `Z = 54,0 mm`), batteria, motori, PCB a `Z = 31,2`, ponte `CN6` | Verifica ingombri verticali e colonnine M3 |
| `03_Vista_Frontale_Posteriore.svg` | Prospetti frontale e posteriore (116 × 54 mm) con dettaglio Baia Frontale 5P (magneti N/S + chiave asimmetrica) e pannello posteriore (USB-C, `SW7`, `LED5/6`) | Quote aperture scocca anteriore e posteriore |
| `04_Schema_Blocchi_RevA1.svg` | Schema a blocchi elettronico completo e Power Tree (`BQ25606`, `TPS61088` 6V, `TPS61023` 5V, `TLV62569` 3,3V, blocco motori `Q6`, bus I²C/SPI/I²S/PCNT, 3 baie) | Presentazioni didattiche e documentazione firmware |

---

## 2. Serie di Render Industriali Ad Alta Risoluzione (`renders\`)

Generati in coerenza estetica con i render di riferimento in `..\Reference_Renders\` e corretti secondo le specifiche Rev A.1 (4 pulsanti a croce, USB-C + switch sul retro, muso pulito senza ultrasuoni fissi, etichette in italiano):

1. `renders\render_01_front_ortho.jpg` — **Vista Ortogonale Frontale** (Baia Magnetica Frontale 5P con cornice arancione, ruote incassate, ruotino anteriore, luce da terra 7 mm).
2. `renders\render_02_rear_ortho.jpg` — **Vista Ortogonale Posteriore** (USB-C, interruttore a slitta `MSK12C02`, LED stato carica rosso/blu, Top Bay visibile sul dorso).
3. `renders\render_03_bottom_ortho.jpg` — **Vista Ortogonale Inferiore** (Pad dorati Dock 5V `CN6` + magneti di allineamento, Bottom Bay 5P, ruotino pivottante, ruote motrici, 4 viti M3).
4. `renders\render_04_cutaway_it.jpg` — **Esploso Tecnico Interno (Etichette in Italiano)** (Scocca superiore, Display IPS + 4 tasti + Barra LED RGB, PCB ESP32-S3 Rev A.1, Doppio DRV8873, LiPo 1S 3000 mAh, Motoriduttori 6V con encoder, Guscio Blu Cobalto).
5. `renders\render_05_complete_kit.jpg` — **Kit Completo da Laboratorio STEM** (Rover sulla Dock Magnetica di ricarica 5V + i 4 moduli magnetici: Pinza frontale, Porta-penna plotter, Sensore ToF, Line Follower).

---

## 3. Prompt di Riferimento (Per Eventuali Varianti Future)

- **DNA Visivo Comune (includere sempre):** *"Compact low-profile rounded pebble STEM rover (124×116×54 mm), matte white smooth polycarbonate upper shell, cobalt blue (#1D4ED8) lower chassis, crisp safety orange (#F97316) parting-line trim, recessed black rubber tires with cobalt blue 5-spoke rims and orange accent rings, top HMI with 4-LED diffused RGB bar + flush color IPS display + 4 cross-layout tactile buttons (blue arrows + orange OK), clean studio lighting, photorealistic industrial design render."*
- **Coerenza Rev A.1:** evitare sensori ultrasuoni permanenti sul muso (usare la Baia Magnetica Frontale 5P); posizionare USB-C, switch `MSK12C02` e LED R/B sul bordo posteriore; usare esattamente 4 pulsanti utente sul dorso (`FWD`, `LEFT`, `RIGHT`, `OK`).
