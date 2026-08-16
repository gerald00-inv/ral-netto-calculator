# Calcolatore RAL → Netto — Jet HR

Prototipo web che calcola lo stipendio netto annuo e mensile a partire dalla RAL (Retribuzione Annua Lorda), con il dettaglio completo di contributi, IRPEF, detrazioni e addizionali — voce per voce, non solo il numero finale.

**Sito live:** https://gerald00-inv.github.io/ral-netto-calculator/ (attivo dopo il primo push + abilitazione di GitHub Pages, vedi sotto)
**Repository:** https://github.com/gerald00-inv/ral-netto-calculator
**Anno d'imposta:** 2026

---

## Cosa fa

1. Inserisci RAL, mensilità (12/13/14), tipo di contratto (privato/pubblico/apprendistato), durata del contratto (indeterminato/determinato), mesi effettivamente lavorati nell'anno (12 di default), regione e comune di residenza.
2. Premi **"Calcola il tuo netto"**.
3. Vedi netto (annuo, o del periodo se hai lavorato meno di 12 mesi), netto mensile, aliquota effettiva e la tabella a cascata con ogni trattenuta e ogni bonus, dal lordo al netto.

Il caso di riferimento resta **Milano/Lombardia, anno intero** (l'esempio della traccia originale), ma il calcolatore copre **tutte le regioni italiane** (incluse le due province autonome di Trento e Bolzano) per l'addizionale regionale, un comune di riferimento per regione per l'addizionale comunale (override manuale sempre disponibile per qualunque altro comune), e **periodi di lavoro parziali nell'anno** con la relativa distinzione tempo determinato/indeterminato.

### Periodo di lavoro parziale e tempo determinato/indeterminato

Con il valore di default (12 mesi lavorati), tempo determinato e indeterminato producono **lo stesso identico risultato** — è la stessa RAL, per l'anno intero. La distinzione conta solo per periodi più corti: la detrazione lavoro dipendente (art. 13 TUIR) ha un **minimo garantito** fisso (non proporzionato ai mesi lavorati) di 690€ per il tempo indeterminato e **1.380€ per il tempo determinato** — una tutela più ampia per chi è strutturalmente più esposto a contratti brevi. Sotto una certa soglia di mesi lavorati, questo minimo supera l'importo proporzionale ordinario e diventa quello effettivamente applicato: è lì che le due durate iniziano a dare un netto diverso. Dettagli completi, incluso il ragguaglio ad anno anti-abuso per il bonus da basso reddito, in `docs/RICERCA-NORMATIVA.md` §6-bis.

## Perché single-file

Il progetto è un unico `index.html` (HTML + CSS + JavaScript vanilla, `type="module"`), senza framework, senza build step, senza dipendenze runtime a parte Google Fonts. La scelta è deliberata (vedi `STACK-TECNOLOGICO.md` nella cartella del progetto per il ragionamento completo): per uno strumento di calcolo mono-pagina, la logica fiscale è il prodotto, non l'infrastruttura attorno. Zero build significa anche zero rischio che un bundler nasconda o alteri la logica tra il codice sorgente e quello che gira nel browser.

Il file resta comunque organizzato secondo lo stesso principio che avrebbe guidato una versione con framework: **dati normativi**, **logica di calcolo** e **presentazione** sono sezioni separate dentro allo `<script>`, con le funzioni di calcolo pure (input → output, nessun side-effect) e ogni costante numerica commentata con la fonte di legge.

## Come funziona il calcolo

Ordine delle operazioni (dettagliato in [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md)):

```
RAL
 − Contributi INPS (9,19% privato / 8,80% pubblico / 5,84% apprendistato)
 = Imponibile fiscale
 → IRPEF lorda (scaglioni 23% / 33% / 43%, calcolo marginale)
 − Detrazione lavoro dipendente (art. 13 TUIR)
 − Ulteriore detrazione "taglio cuneo" (L. 207/2024, fascia 20-40k)
 = IRPEF netta (mai negativa)
 − Addizionale regionale (il meccanismo dipende dalla regione: marginale, flat per scaglione o caso speciale — vedi sotto)
 − Addizionale comunale (soglia di esenzione configurabile)
 + Trattamento integrativo, se spettante (DL 3/2020)
 + Somma cuneo fiscale esente, se spettante (L. 207/2024, RC ≤ 20.000€)
 = NETTO ANNUO
```

Ogni funzione nello `<script>` di `index.html` porta un commento con l'articolo di legge o la circolare di riferimento. La funzione centrale è `calcolaNetto(input)`: prende RAL, mensilità, contratto, regione e i parametri comunali, e restituisce un oggetto con **tutte** le voci intermedie (è quello che popola la tabella a cascata).

### Regioni coperte — tutte le 20 regioni italiane + 2 province autonome

L'addizionale regionale IRPEF **non usa un unico meccanismo su tutto il territorio**, e soprattutto **il meccanismo è cambiato nel tempo**. Fino al 2014 diverse regioni applicavano un'aliquota "flat": individuato lo scaglione di appartenenza, la sua aliquota si applicava all'**intero** reddito imponibile. Dal 2015, il **D.Lgs. 68/2011 art. 6 c.4** impone alle regioni aliquote "differenziate e crescenti" allineate agli scaglioni IRPEF nazionali "a salvaguardia dei criteri di progressività" — un vincolo che ha reso illegittimo il vecchio flat (che produce salti regressivi alle soglie) e ha spinto le regioni al calcolo **marginale**, identico all'IRPEF nazionale. Prova diretta: pagine ufficiali di Emilia-Romagna e Piemonte documentano il passaggio dal flat (pre-2015) al marginale (oggi).

Nel 2026, quindi, quasi tutte le regioni usano il **marginale**. Restano due sole eccezioni verificate, entrambe con una clausola di favore che deroga al marginale per i redditi più bassi: **Lazio** e **Umbria** (flat sotto una soglia, poi marginale). Valle d'Aosta e Provincia di Trento hanno un'esenzione totale sotto soglia, non una deroga di meccanismo.

| Regione / Provincia | Meccanismo | Aliquota (2026) |
|---|---|---|
| **Lombardia** (default) | marginale | 1,23% – 1,73% |
| Lazio | flat sotto 28.000€, poi marginale | 1,73% / 3,33% |
| Campania | marginale | 1,73% – 3,33% |
| Veneto | marginale (aliquota unica) | 1,23% |
| Emilia-Romagna | marginale (era flat fino al 2014) | 1,33% – 3,33% |
| Piemonte | marginale (era flat fino al 2014) | 1,62% – 3,33% |
| Marche | marginale | 1,23% – 1,73% |
| Abruzzo | marginale | 1,67% – 3,33% |
| Molise | marginale | 2,03% – 3,63% (aliquota più alta d'Italia) |
| Basilicata | marginale (aliquota unica) | 1,23% |
| Calabria | marginale (aliquota unica) | 1,73% |
| Friuli-Venezia Giulia | marginale | 0,70% / 1,23% |
| Liguria | marginale | 1,23% – 3,23% |
| Puglia | marginale | 1,33% – 3,33% |
| Sardegna | marginale (aliquota unica) | 1,23% |
| Sicilia | marginale (aliquota unica) | 1,23% |
| Toscana | marginale | 1,42% – 3,33% |
| Umbria | flat sotto 28.000€, poi marginale, − 150€ tra 28-50k | 1,23% – 3,33% |
| Valle d'Aosta | esenzione sotto 15.000€, poi flat | 0% / 1,23% |
| Provincia di Trento | esenzione sotto 30.000€ (deduzione di base), poi marginale | 0% / 1,23% / 1,73% |
| Provincia di Bolzano | marginale con detrazione fissa (430,50€) | 1,23% / 1,73% |

⚠️ **Nota sulla confidenza**: il meccanismo è verificato su fonte primaria esplicita e aggiornata (documento ufficiale regionale o istruzioni AdE) per Lombardia, Marche, Emilia-Romagna, Piemonte, Toscana, Puglia, Molise, Lazio (quest'ultimo anche incrociato con un calcolatore esterno indipendente). Per Campania, Abruzzo, Friuli-Venezia Giulia, Liguria e le due province autonome, il calcolo marginale è la lettura più coerente con il quadro giuridico generale (D.Lgs. 68/2011) ma non è stato verificato con una formula esplicita specifica per quella regione — è dichiarato come tale. Dettagli, fonti e livelli di confidenza per singola regione: `docs/RICERCA-NORMATIVA.md` §9a.

### Comuni coperti

Un capoluogo per regione (21 in totale) con addizionale comunale precompilata (aliquota + eventuale soglia di esenzione), selezionabile a cascata dopo aver scelto la regione. Per qualunque altro comune, l'opzione **"Altro comune"** lascia i due campi (aliquota % e soglia €) liberamente editabili e mostra un link diretto al **portale ufficiale del MEF** per cercare l'aliquota esatta di qualsiasi comune italiano (quasi 7.900, impossibile censirli tutti a mano). Quattro capoluoghi (Torino, Genova, Cagliari, Potenza) applicano in realtà scaglioni comunali propri più articolati: per questi si usa l'aliquota di base come approssimazione dichiarata, con invito a personalizzare per un calcolo di precisione. Trento e Bolzano non applicano addizionale comunale (0%). Fonte: Dipartimento delle Finanze MEF e Agenzia delle Entrate (elenco annuale addizionali comunali) — dettagli in `docs/RICERCA-NORMATIVA.md` §9b.

### UX: sezioni numerate e spiegazione in pagina

Il form è organizzato in **3 sezioni numerate** (Retribuzione, Contratto, Località fiscale) invece di un elenco piatto di campi, e sotto i risultati compare una sezione compatta **"Come funziona il calcolo"** (6 passaggi, dalla RAL al netto) direttamente in pagina, senza dover aprire `docs/RICERCA-NORMATIVA.md` per capire la logica. Entrambe le scelte nascono dallo studio di calcolatori di riferimento come stipendionettocalcolatore.it, adattandone la struttura (sezioni tematiche, contesto vicino ai numeri, link alle fonti primarie) allo stile editoriale minimale di Jet HR — senza il contenuto SEO-heavy (guide, articoli, calcolatori correlati) che avrebbe snaturato un tool pensato per stare su una schermata.

## Semplificazioni dichiarate

Il prototipo copre un **caso standard**: dipendente a tempo indeterminato, anno intero, nessun carico di famiglia, nessun altro reddito, anno d'imposta 2026. Nello specifico, **non sono modellati**:

- Il +1% di contributi INPS oltre la prima fascia pensionabile (56.224€) e il massimale contributivo (122.295€) — rilevanti solo per RAL molto alte.
- Detrazioni per carichi di famiglia (art. 12 TUIR) e oneri detraibili (art. 15 TUIR).
- TFR, premi di produttività detassati, imposte sostitutive, regimi impatriati, bonus mamme.
- Le aliquote contributive per contratto pubblico (8,80%) e apprendistato (5,84%) sono valori di riferimento comparativo da calcolatori esistenti, non verificati su fonte primaria con lo stesso rigore del 9,19% privato (fonte INPS/L. 335/1995).
- Per Campania, Abruzzo, Friuli-Venezia Giulia, Liguria e le due province autonome, il meccanismo marginale dell'addizionale regionale è dedotto dal quadro giuridico generale (D.Lgs. 68/2011), non verificato con una formula esplicita specifica per quella regione (vedi sopra).
- Per i 4 comuni con scaglioni comunali propri (Torino, Genova, Cagliari, Potenza) si usa l'aliquota di base come approssimazione, non lo scaglione completo (soglie non reperite con precisione).

Tutte le assunzioni sono dichiarate anche in pagina (box "assunzioni" nell'hero + disclaimer sopra il footer). Elenco completo: [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §11 e §13.

## Design

Interfaccia fedele al design system Jet HR: palette sabbia/ink a due sfondi, accento lime riservato ai valori positivi, tipografia Plus Jakarta Sans con tracking negativo sui titoli, componenti (input, segmented, tabella, sezione scura, footer) ripresi 1:1 dai token in `jet-hr-design-system.md`.

## Test

Il motore di calcolo esegue automaticamente, a ogni caricamento della pagina, una batteria di 48 casi noti (RAL 20k/30k/35k/50k/60k, coerenza della cascata, calcolabilità di tutte le regioni, minimo garantito per periodi lavorati brevi, ragguaglio ad anno) confrontati con i valori verificati in `docs/RICERCA-NORMATIVA.md` §12. Apri la console del browser (F12) per vedere l'esito — la tabella si chiama **"Test motore di calcolo RAL→Netto"**.

Il caso di riferimento principale è **RAL 30.000€, Milano, 13 mensilità**: netto annuo atteso ≈ 23.425,52€, netto mensile ≈ 1.801,96€.

## Sviluppo locale

Nessun build. Apri `index.html` in un browser, oppure servilo con un server statico qualsiasi:

```bash
python3 -m http.server 8000
# poi apri http://localhost:8000
```

## Pubblicazione su GitHub Pages

Il repository locale è già inizializzato con un primo commit e il remote configurato. Per pubblicarlo:

1. Crea su github.com un repository vuoto **pubblico** chiamato `ral-netto-calculator` sotto l'account `gerald00-inv` (senza README/licenza/gitignore iniziali, per non entrare in conflitto con quelli già presenti qui).
2. Da questa cartella:
   ```bash
   git branch -M main
   git push -u origin main
   ```
3. Su GitHub: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, branch `main`, cartella `/ (root)` → **Save**.
4. Dopo qualche minuto il sito sarà live su **https://gerald00-inv.github.io/ral-netto-calculator/**.

In alternativa, se hai GitHub CLI autenticato (`gh auth login`), un unico comando crea il repo, fa il push e lo rende pubblico:
```bash
gh repo create gerald00-inv/ral-netto-calculator --public --source=. --remote=origin --push
```
(l'attivazione di Pages resta comunque da fare manualmente al punto 3, oppure con `gh api` se preferisci automatizzarla).

## Struttura del repository

```
ral-netto-calculator/
├── index.html                    # l'intero prototipo: HTML + CSS + JS
├── docs/
│   └── RICERCA-NORMATIVA.md      # fonti normative, formule, esempio verificato
└── README.md
```

## Limiti dichiarati

Questo è un prototipo dimostrativo, non un prodotto Jet HR ufficiale né un sostituto di consulenza fiscale o del cedolino reale. Non salva né trasmette alcun dato: tutto il calcolo avviene nel browser dell'utente.
