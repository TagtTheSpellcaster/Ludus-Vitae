# LUDUS VITAE

![Version](https://img.shields.io/badge/version-1.3.3-d4a346?style=flat-square&labelColor=171511)
![License](https://img.shields.io/badge/license-AGPL--3.0-8a6d3b?style=flat-square&labelColor=171511)
![Rule](https://img.shields.io/badge/rule-B3%2FS23-e8b85c?style=flat-square&labelColor=171511)
![Topology](https://img.shields.io/badge/topology-Toroidal%202D%20%2F%203D-5c4928?style=flat-square&labelColor=171511)
![HTML5](https://img.shields.io/badge/HTML5-Canvas-c8a265?style=flat-square&labelColor=171511)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla%20ES6%2B-b08742?style=flat-square&labelColor=171511)
![Dependencies](https://img.shields.io/badge/dependencies-Zero%20Build-6e614d?style=flat-square&labelColor=171511)

**LUDUS VITAE** è un simulatore interattivo del **Gioco della Vita di John Horton Conway (B3/S23)** ambientato su una superficie a **topologia toroidale**, con doppia modalità di rappresentazione (**Toro 2D** planare e **Toro 3D** prospettico ruotabile) e un'interfaccia ispirata alle macchine meccaniche di calcolo in carbone, bronzo e ottone.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Ludus-Vitae/)

---

## Caratteristiche principali

- **Motore cellulare toroidale (B3/S23):** griglia rettangolare con condizioni al contorno periodiche su entrambi gli assi ($W \times H$). I bordi opposti sono connessi topologicamente: qualsiasi configurazione o navicella che attraversa un margine rientra istantaneamente dal lato opposto.
- **Doppia rappresentazione topologica (Toro 2D / Toro 3D):**
  - **Toro 2D:** griglia ortogonale ad alta nitidezza per il disegno diretto, la timbratura dei pattern e l'ispezione puntuale delle celle.
  - **Toro 3D:** proiezione prospettica tridimensionale ruotabile con mouse o touch (con inerzia, auto-rotazione opzionale, zoom tramite rotella e illuminazione direzionale sui tasselli rialzati), dedicata all'esplorazione visiva della continuità topologica.
- **Strumenti di editing interattivo:**
  - Modalità **Disegna / Cancella** con trascinamento continuo anche su mondo vuoto.
  - Modalità **Timbro Pattern** con anteprima in tempo reale sul cursore, rotazione di $90^\circ$ e riflessione orizzontale.
- **Archivio di configurazioni note:** oltre 25 pattern preimpostati suddivisi per tassonomia:
  - *Still Lifes:* Block, Bee-hive, Loaf, Boat, Tub, Pond, Ship, Eater 1.
  - *Oscillatori:* Blinker, Toad, Beacon, Clock, Pulsar, Penta-decathlon, Figure Eight, Kok's Galaxy.
  - *Spaceships:* Glider, LWSS, MWSS, HWSS, Copperhead.
  - *Guns:* Gosper Glider Gun, Simkin Glider Gun.
  - *Methuselahs:* R-pentomino, Diehard, Acorn, Pi-heptomino, Rabbits.
- **Controlli di simulazione e diagnostica:** avvio/pausa, avanzamento a passo singolo, generazione casuale, regolazione della frequenza (da 1 a 60 gen/s), tre dimensioni della matrice ($72 \times 44$, $96 \times 58$, $128 \times 76$), scia termica delle celle recenti e scheda dedicata alle regole e alla storia dell'automa.

---

## Struttura e utilizzo

L'applicazione è distribuita come singolo file HTML autonomo (`machina_vitae.html`) e non richiede compilazione né dipendenze locali:

1. Clona o scarica il repository.
2. Apri il file `machina_vitae.html` in un browser moderno (Chrome, Firefox, Edge, Safari).

```bash
git clone https://github.com/<utente>/ludus-vitae.git
cd ludus-vitae
```

---

## Controlli dell'interfaccia

| Comando | Funzione |
| :--- | :--- |
| `AVVIA` / `PAUSA` | Avvia o sospende l'evoluzione continua delle generazioni |
| `PASSO` | Avanza la simulazione di esattamente una generazione |
| `SVUOTA` | Azzera tutte le celle della griglia e riporta il contatore a 0 |
| `CASUALE` | Popola la matrice con una distribuzione pseudo-casuale |
| `TORO 2D` / `TORO 3D` | Commuta tra vista planare modificabile e modello 3D esplorabile |
| `DISEGNA / CANCELLA` | Attiva o disattiva singole celle tramite clic o trascinamento (vista 2D) |
| `TIMBRO PATTERN` | Posiziona il pattern selezionato dall'archivio nel punto cliccato (vista 2D) |
| `RUOTA 90°` / `RIFLETTI` | Trasforma l'orientamento del pattern attivo prima del posizionamento |

---

## Licenza

Questo progetto è distribuito sotto i termini della licenza **GNU Affero General Public License v3.0 (AGPL-3.0)**. Consulta il file `LICENSE` per il testo completo della licenza.
