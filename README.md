# Alpi 4000 — Planner Tappe

> Strumento di pianificazione per la **Randonnée Alpi 4000** (giugno 2026).
> Unofficial planning tool for the **Alpi 4000 Randonnée** — 1.309 km · 22.215 m D+ · 13 tappe da Bormio.

---

## Cos'è

Un'applicazione web single-file (zero dipendenze, zero backend) per pianificare e seguire in tempo reale le 13 tappe dell'Alpi 4000. I tempi di percorrenza sono calcolati segmento per segmento sui GPX ufficiali (2.430 segmenti da ~500 m ciascuno).

Sviluppata per essere distribuita agli iscritti dagli organizzatori: nessuna installazione, funziona aprendo il file HTML in qualsiasi browser, anche da smartphone durante la gara.

L'app ha **due viste** che lavorano sugli stessi dati:

- **Planner** — pianificazione a tavolino: parametri, divisione giorni, soste, ripartenze. Densa di informazioni, pensata per desktop.
- **Modalità registrazione** — vista a schermo intero ottimizzata per il pollice, da usare in sella durante la prova. Si apre col tasto dedicato e si esce in qualsiasi momento tornando al Planner.

---

## Funzionalità

### Pianificazione

- Raggruppamento libero delle 13 tappe in 3–6 giorni con preset bilanciati automaticamente (algoritmo di minimizzazione della varianza del carico)
- Bilanciamento del carico visualizzato con coefficiente di variazione e barra grafica
- Istogramma giornaliero con linee di riferimento a 12h / 16h / 20h
- Tasti **Dividi / Unisci** per spostare manualmente i fine-giornata

### Modelli di stima tempi

Tre modelli fisici selezionabili, applicati su ogni singolo segmento GPX:

| Modello | Input principali | Uso consigliato |
|---|---|---|
| Velocità + VAM | Velocità pianura, VAM salita | Stima rapida da esperienza |
| Potenza media | Watt medi pedalata, peso sistema | Hai un potenziometro |
| FTP + Peso | FTP, % intensità salita/piano | Calibrazione precisa |

Tutti i modelli applicano:

- Fatica cumulativa configurabile (%/giorno). Il tooltip mostra in tempo reale i valori per giorno (G1=100% · G2=97% · …) e ricorda che il calo di rendimento si concentra tra il primo e il secondo giorno, poi tende a stabilizzarsi
- Forchetta Ottimistica / Medio / Conservativa (±5% / -10%)
- Velocità discesa fissa (30 km/h, strade alpine con bici carica)

Il modello a potenza media applica un fattore differenziato: ×1.60 in salita e ×0.80 in piano, coerente con la distribuzione reale dello sforzo in una randonnée.

#### Stima sintetica per ogni modello

Sotto i parametri di ogni modello viene mostrata una riga di sintesi sull'intero tracciato, con la **potenza media stimata** e la **VAM media** (o i watt salita/piano):

- La potenza media è calcolata **ponderata sul tempo** (come Strava), non sulla distanza: le salite, che occupano poca distanza ma molto tempo, pesano correttamente di più
- Serve a confrontare i parametri impostati con i propri dati storici: se la potenza media supera del 10%+ quella di eventi simili, conviene abbassare le intensità

> **Nota sui tre modelli:** non danno lo stesso tempo a parità di potenza media, ed è corretto così. A parità di media, la *distribuzione* dei watt tra salita e piano cambia, e il tempo totale è dominato dalle salite. Per far convergere i modelli si allinea la **potenza in salita** (o la VAM), non la media. Sono tre lenti indipendenti, non tre tarature dello stesso calcolo.

### Budget tempi

- Limite regolamentare: **145 ore** dal via (Sab 20/06/2026)
- Le 145 ore sono il limite per l'omologazione **BRM** (Brevet Randonneurs Mondiaux); oltre, entro la finestra successiva, si ottiene la sola omologazione **BRI** (Brevet Randonneurs Italiani); oltre ancora, nessuna omologazione. Il conteggio parte dalla **partenza individuale**, non dall'apertura. Dettagli nel tooltip della sezione
- Calcolo automatico scadenza, elapsed totale, soste (comprese le pause notturne), margine residuo
- Barra progressiva con allerta visiva se sforamento

### Tracking in gara — Modalità registrazione

La registrazione live degli orari avviene nella **Modalità registrazione**, una vista a schermo intero pensata per l'uso col pollice in condizioni difficili (sole, mani sudate, una mano sola):

- **Tastone** ad alta visibilità che alterna in sequenza `partenza Bormio → arrivo tappa 1 → ripartenza tappa 1 → …`, registrando l'ora corrente con un tocco
- **Correzione fine:** tasti **−1 / +1 minuto** sull'ultimo orario registrato
- **Correzione esatta:** campo HH:MM editabile con tasto **✓ Conferma** per impostare un'ora precisa (utile per registrazioni in forte ritardo)
- **Annulla** dell'ultimo passaggio
- Dato centrale: **arrivo finale previsto** ricalcolato sull'andatura tenuta finora, e **margine sulle 145h** (verde/giallo/rosso)
- **Rimodulazione rapida giorni:** comando "🛏 Fermati qui / ▶ Prosegui oltre" sul prossimo waypoint. "Fermati qui" imposta il fine-giornata sul punto corrente (con ripartenza al mattino successivo) e mostra un avviso che invita a rivedere con calma la divisione delle giornate nel Planner alla sosta notturna

Le **correzioni manuali** restano sempre possibili anche nella tabella del Planner, tramite i campi **Part.** e **Arr.** di ogni tappa. Le due viste lavorano sugli stessi dati.

### Motore di ricalcolo sull'andatura reale

- **Fattore di rendimento (pf):** confronta i tempi pianificati con quelli effettivi cumulati e scala le tappe future sul ritmo reale. È cumulativo: più passaggi registri, più la stima è stabile. Corregge il livello, non la forma (la distribuzione tra salita e piano resta quella del modello)
- **Coefficiente di affaticamento reale:** se disponibili ≥2 giorni completi, ricalcola il decay e ri-stima le tappe future con il valore osservato invece di quello pianificato
- **Parsing robusto degli orari:** gestisce arrivi dopo mezzanotte e rider più veloci del piano (tolleranza ±4h anticipo / +20h ritardo)

### Controllo plausibilità orari (anti-refuso)

Ad ogni inserimento (arrivo o ripartenza, da tastone o manuale), l'app verifica che l'orario sia fisicamente plausibile e, in caso contrario, segnala senza bloccare:

- **Velocità implicita** sulla tratta fuori scala (< 5 km/h o > 45 km/h)
- **Ripartenza precedente all'arrivo** (sosta negativa)
- **Sosta assurdamente lunga** (> 5h ai checkpoint intermedi, > 18h ai punti di pernottamento)
- **Arrivo precedente alla partenza dal punto prima** (tempo di marcia negativo)

Segnalazione a due livelli: il campo interessato diventa **rosso** (persistente finché non si corregge) e compare un **banner non bloccante** che spiega l'anomalia. Il dato resta comunque salvato: si decide se correggerlo. Un avviso per anomalia, niente raffiche di pop-up.

### Ora di ripartenza (break di giornata)

- Campo **Riparte HH:MM** nell'header del giorno successivo (default 05:00, modificabile globalmente)
- Il valore segue lo spostamento del break: se si sposta la divisione di giorno, l'orario di ripartenza si trasferisce al nuovo punto

### Pre-compilazione soste

- Campo globale "Soste N min → Applica a tutte": sovrascrive tutte le soste in un click

### Persistenza e portabilità

- **Salvataggio automatico** in `localStorage` ad ogni modifica (chiave `alpi4000_planner_2026`): parametri, divisione giorni, soste, orari registrati e modalità attiva restano sullo stesso dispositivo/browser anche chiudendo e riaprendo la pagina. Indicatore "✓ salvato" nella barra
- **Esporta** → file JSON con timestamp, per snapshot pre-gara, confronto scenari o archivio
- **Importa** → ripristina una pianificazione da JSON (compatibile con qualsiasi file esportato dall'app)
- **Reset** → cancella i dati salvati e riparte dai valori predefiniti (con conferma)

---

## Dati tecnici

| Parametro | Valore |
|---|---|
| Tappe | 13 |
| Distanza totale | 1.309 km |
| Dislivello positivo (GPX) | ~25.300 m (+14% rispetto ai dati ufficiali — i GPX catturano micro-ondulazioni) |
| Dislivello ufficiale | 22.215 m |
| Segmenti GPX | 2.430 (lunghezza media ~500 m) |
| Data evento | Sabato 20 giugno 2026, ore 07:00–08:00 |
| Tempo limite | 145 ore |
| Tecnologia | HTML5 + CSS + JavaScript vanilla, zero dipendenze |

---

## Utilizzo

```
1. Scarica alpi4000_planner.html
2. Aprilo in qualsiasi browser (Chrome, Firefox, Safari, anche da smartphone)
3. Nessuna connessione richiesta dopo il download
```

Non serve un server web. Il file funziona in locale (`file://`) e su GitHub Pages.

> **Nota sul salvataggio:** la persistenza in `localStorage` funziona su file locale (`file://`) e su GitHub Pages. Non funziona dentro l'anteprima degli artifact di Claude.ai (sandbox del frame): per i test reali scaricare il file e aprirlo nel browser.

---

## Struttura del file

```
alpi4000_planner.html   ← tutto in un unico file
├── Dati GPX pre-elaborati (SEGS: array segmenti per tappa)
├── CSS (variabili, layout, componenti, vista registrazione)
├── Logica di pianificazione (preset, bilanciamento carico)
├── Motore fisico (3 modelli di calcolo)
├── Sistema di tracking live + ricalcolo sull'andatura reale
├── Controllo plausibilità orari (anti-refuso)
├── Persistenza locale + import/export JSON
├── Modalità registrazione (vista a schermo intero)
└── Rendering HTML dinamico (no framework)
```

---

## Changelog

### v3 — giugno 2026

Revisione completa dopo la sperimentazione sul campo (collaudo su un evento analogo di pari struttura).

**Modalità registrazione (nuova)**

- Vista a schermo intero dedicata alla registrazione in gara, ottimizzata per il pollice
- Tastone ad alta visibilità (alternanza partenza/arrivo/ripartenza), correzione −1/+1 min e campo ora esatta con conferma
- Arrivo finale previsto sull'andatura reale + margine 145h in evidenza
- Comando rapido "Fermati qui / Prosegui oltre" con avviso di rimodulazione
- Accesso da un unico tasto dedicato sotto l'intestazione; uscita verso il Planner sempre disponibile

**Coerenza e correzione bug**

- Registrazione live centralizzata nella sola Modalità registrazione: rimossi dal Planner il tasto verde di registrazione e l'annulla, eliminando il conflitto tra le due interfacce. Nella tabella del Planner restano l'inserimento manuale (Part./Arr.), Dividi/Unisci e Riparte
- Potenza media stimata corretta da **distance-weighted a time-weighted** (coerente con Strava)
- Banner di errore reso visibile anche in Modalità registrazione (correzione z-index)
- Controllo plausibilità orari esteso a soste negative, soste eccessive e arrivi anticipati (prima copriva la sola velocità)

**Informazioni di gara**

- Limite 145h documentato nel tooltip come soglia BRM, con riferimento alle finestre di omologazione BRM/BRI e al conteggio dalla partenza individuale

### v2 — 18 maggio 2026

Aggiornamento percorso tappe 12–13 (destinazione finale da Merano a Laces):

| Tappa | Campo | Precedente | Aggiornato |
|---|---|---|---|
| 12 | Destinazione | Merano | Laces |
| 12 | Distanza | 136 km | 166 km |
| 12 | Dislivello | 1.568 m D+ | 2.001 m D+ |
| 13 | Partenza | Merano | Laces |
| 13 | Distanza | 98 km | 68 km |
| 13 | Dislivello | 2.571 m D+ | 2.138 m D+ |

Ricalcolo segmenti GPX tappe 12 e 13 dai nuovi file ufficiali:

- Tappa 12: 303 segmenti · 165,4 km misurati · 1.844 m D+ misurati
- Tappa 13: 127 segmenti · 67,7 km misurati · 2.112 m D+ misurati

Icone servizi checkpoint — visualizzate sotto il nome della destinazione in ogni riga-tappa:

| Simbolo | Servizio | Note |
|---|---|---|
| 🍽️ | Pasto caldo | `€` se a pagamento |
| 🥪 | Snack / sandwich | |
| 💧 | Bevande | |
| 🛏️ | Pernottamento | |
| 🚿 | Doccia | `€` se a pagamento |
| 🛍️ | Negozio / rifornimento | |
| 🚌 | Transfer organizzato | |

Servizi a pagamento: cibo in tutti i checkpoint con badge TO PAY; doccia esclusivamente a Schilpario. Fonte: documento ufficiale Checkpoints and services (maggio 2026).

---

## Note

- Strumento non ufficiale: i dati GPX sono quelli pubblicati dagli organizzatori su alpi4000.it (maggio 2026).
- I tempi stimati sono indicativi. La forchetta ±5%/-10% riflette variabili non modellabili (condizioni meteo, traffico, fondi stradali, notte).
- Il dislivello positivo GPX (~25.300 m) è superiore a quello ufficiale (~22.215 m) per la nota tendenza dei file GPX a sovrastimare il D+ su profili con rumore altimetrico.

---

## Licenza

Uso libero per scopi non commerciali. Dati GPX © organizzatori Alpi 4000.
