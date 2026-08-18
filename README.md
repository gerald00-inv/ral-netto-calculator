# Calcolatore RAL → Netto — Jet HR

Prototipo web che converte la RAL (Retribuzione Annua Lorda) in stipendio netto, mostrando **ogni singola voce** del passaggio — contributi, IRPEF, detrazioni, addizionali, bonus — non solo il numero finale. Copre tutte le regioni italiane, l'anno d'imposta 2026, e un set realistico di parametri contrattuali.

| | |
|---|---|
| **Sito live** | https://gerald00-inv.github.io/ral-netto-calculator/ *(attivo dopo il primo push + abilitazione GitHub Pages, vedi [Pubblicazione](#pubblicazione-su-github-pages))* |
| **Repository** | https://github.com/gerald00-inv/ral-netto-calculator |
| **Anno d'imposta** | 2026 (L. 199/2025 — Legge di Bilancio 2026) |
| **Stack** | Un solo `index.html`: HTML + CSS + JavaScript vanilla, zero build, zero dipendenze runtime (solo Google Fonts) |

---

## Come si usa

Il form è diviso in tre sezioni:

1. **Retribuzione** — RAL e mensilità (12 / 13 / 14)
2. **Contratto** — tipo (privato / pubblico / apprendistato), durata (indeterminato / determinato), mesi lavorati nell'anno (12 di default)
3. **Località fiscale** — regione, comune (precompila l'addizionale comunale) ed eventuale override manuale di aliquota e soglia di esenzione

Premuto **"Calcola il tuo netto"**, la pagina mostra: netto annuo (o del periodo, se si è lavorato meno di 12 mesi), netto mensile, aliquota effettiva, totale trattenute, e la **tabella a cascata** che ricostruisce il percorso completo dal lordo al netto, voce per voce, con la fonte normativa accanto a ogni riga. Una sezione "Come funziona il calcolo" in fondo alla pagina spiega i sei passaggi in linguaggio piano.

Il caso di riferimento è **RAL 30.000 €, Milano, 13 mensilità → netto ≈ 23.425 €/anno, ≈ 1.802 €/mese**: è l'esempio verificato a mano in [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §12 e incrociato con un calcolatore online indipendente (§12-bis).

## Architettura

Tutto il prototipo vive in un unico `index.html`. La scelta è deliberata (ragionamento completo in `STACK-TECNOLOGICO.md`, nella cartella madre del progetto): per uno strumento di calcolo mono-pagina la logica fiscale **è** il prodotto, e zero build significa zero distanza tra il codice sorgente e ciò che gira nel browser — ogni riga è ispezionabile con "visualizza sorgente".

Dentro lo `<script>`, tre sezioni rigidamente separate:

```
RULES_2026   → DATI: aliquote, scaglioni, soglie — ogni costante commentata
               con la fonte di legge (nessun numero magico nella logica)
engine       → LOGICA: funzioni pure (input → output, zero side-effect),
               componibili e testabili; calcolaNetto() le orchestra
render       → PRESENTAZIONE: legge il form, chiama l'engine, scrive il DOM
```

## Il calcolo

Ordine delle operazioni (il dettaglio normativo completo è in [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md)):

```
RAL (proporzionata ai mesi lavorati, se meno di 12)
 − Contributi INPS          9,19% privato / 8,80% pubblico / 5,84% apprendistato
 = Imponibile fiscale
 → IRPEF lorda              scaglioni 23% / 33% / 43%, calcolo marginale
 − Detrazione lavoro dip.   art. 13 TUIR, con minimo garantito per periodi brevi
 − Ulteriore detr. cuneo    L. 207/2024, fascia 20-40k
 = IRPEF netta              mai negativa
 − Addizionale regionale    meccanismo variabile per regione (vedi sotto)
 − Addizionale comunale     soglia di esenzione, poi aliquota sull'intero imponibile
 + Trattamento integrativo  DL 3/2020, se spettante
 + Somma cuneo esente       L. 207/2024, se reddito ragguagliato ad anno ≤ 20.000€
 = NETTO
```

### Addizionale regionale: tutte le 20 regioni + 2 province autonome

Il dato più importante emerso dalla ricerca: **il meccanismo di calcolo non è uniforme in Italia, ed è cambiato nel tempo**. Fino al 2014 molte regioni applicavano l'aliquota dello scaglione di appartenenza sull'*intero* reddito ("flat"); dal 2015 il D.Lgs. 68/2011 art. 6 c.4 impone aliquote "differenziate e crescenti" allineate agli scaglioni IRPEF — di fatto un obbligo di calcolo **marginale**, documentato dal passaggio storico verificabile sulle pagine ufficiali di Emilia-Romagna e Piemonte.

Nel 2026 quasi tutte le regioni calcolano quindi in modo marginale. Eccezioni verificate e modellate:

- **Lazio** e **Umbria** — clausola di favore: aliquota flat sull'intero imponibile sotto una soglia (28.000 €), calcolo marginale sopra, con detrazione di raccordo
- **Valle d'Aosta** e **Provincia di Trento** — esenzione totale sotto soglia (15.000 € / 30.000 €)
- **Provincia di Bolzano** — marginale con detrazione fissa (430,50 €)

Le aliquote di tutte le 21 giurisdizioni sono nel codice (`RULES_2026.addizionaleRegionale`), ciascuna con fonte normativa e meccanismo dichiarato. Livello di confidenza per singola regione, fonti e cronologia della scoperta: [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §9a.

### Addizionale comunale: 21 capoluoghi + portale MEF

Ogni comune italiano (~7.900) delibera la propria addizionale in autonomia: censirli tutti è irrealistico. La soluzione: selezione a cascata **regione → comune** con un capoluogo per regione precompilato (aliquota + soglia di esenzione), e l'opzione **"Altro comune"** che libera i campi per l'inserimento manuale mostrando il link diretto al [portale ufficiale del MEF](https://www1.finanze.gov.it/finanze2/dipartimentopolitichefiscali/fiscalitalocale/nuova_addcomirpef/sceltaregione.htm), dove si trova l'aliquota esatta di qualsiasi comune.

### Durata del contratto e periodo di lavoro parziale

Con 12 mesi lavorati (default), tempo determinato e indeterminato danno lo stesso risultato. La distinzione emerge con periodi più corti: la detrazione lavoro dipendente viene proporzionata ai mesi, ma il suo **minimo garantito** (690 € indeterminato / **1.380 € determinato**, art. 13 TUIR) è un pavimento fisso non proporzionato — con pochi mesi lavorati diventa l'importo effettivo, ed è lì che le due durate producono un netto diverso. È modellato anche il **ragguaglio ad anno** anti-abuso per il bonus cuneo (art. 1 c. 5 L. 207/2024): un mese pagato molto bene non risulta "basso reddito" solo perché il percepito del periodo è piccolo. Dettagli: [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §6-bis.

## Verifiche

- **48 test automatici** eseguiti a ogni caricamento della pagina (console del browser, F12 → tabella "Test motore di calcolo RAL→Netto"): casi noti per RAL 20k/30k/35k/50k/60k, coerenza della cascata al centesimo, calcolabilità di tutte le 21 regioni, minimo garantito, ragguaglio ad anno.
- **Confronto esterno**: l'output è stato incrociato con un calcolatore online indipendente. Le differenze riscontrate sono interamente spiegate da scelte normative dichiarate; il confronto ha inoltre fatto emergere (e correggere) un errore reale nel meccanismo del Lazio — episodio documentato in [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §12-bis, a dimostrazione che la verifica esterna ha avuto valore diagnostico, non solo di conferma.
- **Esempio verificato a mano**: RAL 30.000 € Milano, riga per riga, in §12.

## Semplificazioni dichiarate

Il prototipo copre un caso standard: **nessun carico di famiglia, nessun altro reddito**, anno d'imposta 2026. Non sono modellati:

- detrazioni per familiari a carico (art. 12 TUIR) e oneri detraibili (art. 15 TUIR);
- il +1% di contributi oltre la prima fascia pensionabile (56.224 €) e il massimale contributivo — rilevanti solo per RAL alte;
- TFR, premi detassati, imposte sostitutive, regimi impatriati, bonus mamme;
- per 4 capoluoghi con scaglioni comunali propri (Torino, Genova, Cagliari, Potenza) si usa l'aliquota di base come approssimazione dichiarata;
- per alcune regioni il meccanismo marginale è dedotto dal quadro giuridico generale e non verificato su formula esplicita regionale (elenco preciso in §9a).

Tutte le assunzioni sono dichiarate anche in pagina (tag nell'hero + disclaimer). Elenco completo: [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §13.

## Aggiornamenti futuri — verso un prodotto completo, senza perdere la semplicità

Il confronto con i calcolatori più completi sul mercato (es. stipendionettocalcolatore.it) mostra molte funzionalità che questo prototipo non ha. Non tutte però meritano di entrarci: Jet HR vende semplicità radicale — pochi input, risposta immediata, niente gergo — e ogni campo in più ha un costo di attenzione che va giustificato. Il criterio guida per ogni evoluzione futura è uno solo:

> **Un'aggiunta entra solo se sposta il netto in modo significativo per l'utente tipo (dipendente o founder di PMI che valuta un'offerta), e solo nella forma più piccola che produce quel valore.** Se un'informazione si può *mostrare* senza chiederla, si mostra e basta; se una nicchia normativa riguarda pochi, si rimanda al consulente invece di aggiungere un campo.

### Priorità alta — molto valore, quasi zero complessità aggiunta

1. **Calcolo inverso netto → lordo.** "Voglio 2.000 € netti al mese: che RAL devo chiedere?" è la vera domanda di chi negozia un'offerta. Costo UI: un solo segmented "RAL → Netto / Netto → RAL" in testa al form; il motore esistente si riusa per iterazione, senza nuove regole fiscali.
2. **Netto della tredicesima mostrato separatamente.** Le mensilità aggiuntive prendono quasi piena IRPEF (le detrazioni si spalmano su quelle ordinarie): 50–200 € in meno a parità di lordo. È il caso perfetto del criterio sopra: **zero input in più**, solo una riga in più nei risultati — informazione mostrata, non chiesta.
3. **Familiari a carico, in versione essenziale.** È la semplificazione attuale più costosa in termini di realismo (centinaia di euro di differenza). La forma Jet HR: *due* soli campi (coniuge a carico sì/no, numero figli 21+ a carico) — non i sei campi della concorrenza (quota di ripartizione, ascendenti conviventi, bonus dedicati), che coprono casi via via più rari a costo di un form intimidatorio.
4. **"Parametri aggiornati al [data]" in pagina.** Elemento di fiducia a costo zero, coerente con le fonti già citate riga per riga nella tabella.

### Priorità media — utili, ancora compatibili con lo stile

5. **Fringe benefit e buoni pasto esenti** — un solo campo "€/anno esenti" che si somma al netto: rilevante per le PMI, banale da modellare.
6. **Tabella rapida RAL → netto** — 5-6 fasce comuni (25k/30k/40k/50k/70k) cliccabili che precompilano il form: entry point immediato per chi non ha ancora un numero preciso in mente.
7. **Barra di composizione della retribuzione** — una sola barra orizzontale (netto / contributi / imposte) sopra la tabella: visiva ma sobria, realizzabile nei token del design system senza librerie.

### Deliberatamente esclusi — romperebbero la semplicità

- **Override manuali tecnici** (aliquota INPS libera, azienda sopra/sotto 15 dipendenti, forzatura del bonus 100 €): differenze marginali (~100 €/anno) al prezzo di campi che l'utente tipo non sa compilare. Il bonus resta automatico e spiegato in tabella.
- **Nicchie normative** (bonus mamme, regime impatriati, ascendenti conviventi): triplicano la superficie di manutenzione per pochi utenti; meglio un disclaimer che rimanda al consulente.
- **Confronto anno su anno (2025 vs 2026)**: invecchia male ed è già raccontato dalla riga IRPEF con le aliquote correnti.
- **Hub di contenuti SEO** (FAQ estese, guide, calcolatori correlati, blog): è la strategia di una media company che vive di traffico; per Jet HR il calcolatore è una dimostrazione di competenza del prodotto, non una property editoriale. Il tool resta una pagina sola.

### Manutenzione ricorrente (indipendente dalle funzionalità)

- **Aggiornamento annuale dei parametri** (`RULES_2026` → `RULES_2027`): scaglioni IRPEF, aliquote regionali/comunali, soglie del cuneo. La struttura rules-as-data è pensata per questo: si aggiorna il blocco dati, la logica non si tocca, i test in console segnalano subito se un caso noto si rompe.
- **Verifica periodica delle regioni a confidenza media** (elenco in §9a della ricerca) man mano che le regioni pubblicano tabelle ufficiali con formule esplicite.
- **Completamento dei 4 comuni a scaglioni propri** (Torino, Genova, Cagliari, Potenza) quando le soglie esatte saranno reperite su delibera.

## Design

Fedele al design system Jet HR (`jet-hr-design-system.md` nella cartella madre): due soli sfondi (sabbia `#F1F3EE` e ink `#16180F`), accento lime riservato ai valori positivi, tipografia Plus Jakarta Sans con tracking negativo sui titoli, numeri `tabular-nums`, logo ufficiale fornito dal brand (favicon, nav, footer). Responsive mobile-first, label associate, focus visibile, contrasto AA, risultati annunciati con `aria-live`.

## Sviluppo locale

Nessun build: apri `index.html` nel browser, oppure servilo con un server statico:

```bash
python3 -m http.server 8000   # → http://localhost:8000
```

## Pubblicazione su GitHub Pages

Il repository locale è già inizializzato, con i commit e il remote configurati. Per pubblicare:

1. Crea su github.com un repository **pubblico** vuoto chiamato `ral-netto-calculator` sotto l'account `gerald00-inv` (senza README/licenza iniziali).
2. Da questa cartella: `git branch -M main && git push -u origin main`
3. Su GitHub: **Settings → Pages → Source: "Deploy from a branch"**, branch `main`, cartella `/ (root)` → **Save**.
4. Dopo qualche minuto il sito è live su `https://gerald00-inv.github.io/ral-netto-calculator/`.

In alternativa, con GitHub CLI autenticato: `gh repo create gerald00-inv/ral-netto-calculator --public --source=. --remote=origin --push` (Pages resta da attivare come al punto 3).

## Struttura del repository

```
ral-netto-calculator/
├── index.html                  # l'intero prototipo: dati, motore, UI, test
├── docs/
│   └── RICERCA-NORMATIVA.md    # fonti normative, formule, esempi verificati
├── README.md
├── LICENSE
└── .gitignore
```

## Limiti

Prototipo dimostrativo: non è un prodotto Jet HR ufficiale, non sostituisce il cedolino né una consulenza fiscale. Nessun dato viene salvato o trasmesso: tutto il calcolo avviene nel browser.
