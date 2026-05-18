Alpi 4000 — Planner Tappe
> Strumento di pianificazione per la **Randonnée Alpi 4000** (giugno 2026).  
> Unofficial planning tool for the **Alpi 4000 Randonnée** — 1,309 km · 22,215 m D+ · 13 tappe da Bormio.
---
Cos'è
Un'applicazione web single-file (zero dipendenze, zero backend) per pianificare e seguire in tempo reale le 13 tappe dell'Alpi 4000. I tempi di percorrenza sono calcolati segmento per segmento sui GPX ufficiali (2.430 segmenti da ~500 m ciascuno).
Sviluppata per essere distribuita agli iscritti dagli organizzatori: nessuna installazione, funziona aprendo il file HTML in qualsiasi browser, anche da smartphone durante la gara.
---
Funzionalità
Pianificazione
Raggruppamento libero delle 13 tappe in 3–6 giorni con preset bilanciati automaticamente (algoritmo di minimizzazione della varianza del carico)
Bilanciamento del carico visualizzato con coefficiente di variazione e barra grafica
Istogramma giornaliero con linee di riferimento a 12h / 16h / 20h
Modelli di stima tempi
Tre modelli fisici selezionabili, applicati su ogni singolo segmento GPX:
Modello	Input principali	Uso consigliato
Velocità + VAM	Velocità pianura, VAM salita	Stima rapida da esperienza
Potenza media	Watt medi pedalata, peso sistema	Hai un potenziometro
FTP + Peso	FTP, % intensità salita/piano	Calibrazione precisa
Tutti i modelli applicano:
Fatica cumulativa configurabile (%/giorno)
Forchetta Ottimistica / Medio / Conservativa (±5% / -10%)
Velocità discesa fissa (30 km/h, strade alpine con bici carica)
Il modello a potenza media applica un fattore differenziato: ×1.60 in salita e ×0.80 in piano, coerente con la distribuzione reale dello sforzo in una randonnée.
Budget tempi
Limite regolamentare: 145 ore dal via (Sab 20/06/2026)
Calcolo automatico scadenza, elapsed totale, soste (comprese le pause notturne), margine residuo
Barra progressiva con allerta visiva se sforamento
Tracking in gara
Tasto "Registra passaggio" nella sezione Budget: registra con un click l'ora corrente in sequenza (`partenza Bormio → arrivo tappa 1 → partenza tappa 1 → …`), saltando i campi già compilati
Annulla risale la sequenza: cancella l'ultimo passaggio registrato, anche se inserito manualmente
Input manuali HH:MM per inserimento retroattivo
Calcolo del fattore di rendimento reale: confronta tempi pianificati vs effettivi per giornata completata
Coefficiente di affaticamento reale: se disponibili ≥2 giorni completi, ricalcola il decay e ri-stima le tappe future con il valore osservato invece di quello pianificato
Parsing robusto degli orari: gestisce arrivi dopo mezzanotte e rider più veloci del piano (tolleranza ±4h anticipo / +20h ritardo)
Ora di ripartenza (break di giornata)
Campo Riparte HH:MM nell'header del giorno successivo (default 05:00, modificabile globalmente)
Il valore segue lo spostamento del break: se si sposta la divisione di giorno, l'orario di ripartenza si trasferisce al nuovo punto
Pre-compilazione soste
Campo globale "Soste N min → Applica a tutte": sovrascrive tutte le soste in un click
---
Dati tecnici
Parametro	Valore
Tappe	13
Distanza totale	1.309 km
Dislivello positivo (GPX)	~25.300 m (+14% rispetto ai dati ufficiali — i GPX catturano micro-ondulazioni)
Dislivello ufficiale	22.215 m
Segmenti GPX	2.430 (lunghezza media ~500 m)
Data evento	Sabato 20 giugno 2026, ore 07:00–08:00
Tempo limite	145 ore
Tecnologia	HTML5 + CSS + JavaScript vanilla, zero dipendenze
---
Utilizzo
```
1. Scarica alpi4000_planner.html
2. Aprilo in qualsiasi browser (Chrome, Firefox, Safari, anche da smartphone)
3. Nessuna connessione richiesta dopo il download
```
Non serve un server web. Il file funziona in locale (`file://`).
---
Struttura del file
```
alpi4000_planner.html   ← tutto in un unico file
├── Dati GPX pre-elaborati (SEGS: array segmenti per tappa)
├── CSS (variabili, layout, componenti)
├── Logica di pianificazione (preset, bilanciamento carico)
├── Motore fisico (3 modelli di calcolo)
├── Sistema di tracking live
└── Rendering HTML dinamico (no framework)
```
---
Changelog
v2 — 18 maggio 2026
Aggiornamento percorso tappe 12–13 (destinazione finale da Merano a Laces):
Tappa	Campo	Precedente	Aggiornato
12	Destinazione	Merano	Laces
12	Distanza	136 km	166 km
12	Dislivello	1.568 m D+	2.001 m D+
13	Partenza	Merano	Laces
13	Distanza	98 km	68 km
13	Dislivello	2.571 m D+	2.138 m D+
Ricalcolo segmenti GPX tappe 12 e 13 dai nuovi file ufficiali:
Tappa 12: 303 segmenti · 165,4 km misurati · 1.844 m D+ misurati
Tappa 13: 127 segmenti · 67,7 km misurati · 2.112 m D+ misurati
Icone servizi checkpoint — visualizzate sotto il nome della destinazione in ogni riga-tappa:
Simbolo	Servizio	Note
🍽️	Pasto caldo	`€` se a pagamento
🥪	Snack / sandwich	
💧	Bevande	
🛏️	Pernottamento	
🚿	Doccia	`€` se a pagamento
🛍️	Negozio / rifornimento	
🚌	Transfer organizzato	
Servizi a pagamento: cibo in tutti i checkpoint con badge TO PAY; doccia esclusivamente a Schilpario. Fonte: documento ufficiale Checkpoints and services (maggio 2026).
---
Note
Strumento non ufficiale: i dati GPX sono quelli pubblicati dagli organizzatori su alpi4000.it (maggio 2026).
I tempi stimati sono indicativi. La forchetta ±5%/-10% riflette variabili non modellabili (condizioni meteo, traffico, fondi stradali, notte).
Il dislivello positivo GPX (~25.300 m) è superiore a quello ufficiale (~22.215 m) per la nota tendenza dei file GPX a sovrastimare il D+ su profili con rumore altimetrico.
---
Licenza
Uso libero per scopi non commerciali. Dati GPX © organizzatori Alpi 4000.
