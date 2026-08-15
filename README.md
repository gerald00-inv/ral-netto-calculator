# Calcolatore RAL → Netto — Jet HR

Prototipo web che calcola lo stipendio netto annuo e mensile a partire dalla RAL (Retribuzione Annua Lorda), con il dettaglio completo di contributi, IRPEF, detrazioni e addizionali — voce per voce, non solo il numero finale.

**Sito live:** https://gerald00-inv.github.io/ral-netto-calculator/ (attivo dopo il primo push + abilitazione di GitHub Pages, vedi sotto)
**Repository:** https://github.com/gerald00-inv/ral-netto-calculator
**Anno d'imposta:** 2026

---

## Cosa fa

1. Inserisci RAL, mensilità (12/13/14), tipo di contratto (privato/pubblico/apprendistato), regione di residenza e, se vuoi, l'aliquota/soglia dell'addizionale comunale.
2. Premi **"Calcola il tuo netto"**.
3. Vedi netto annuo, netto mensile, aliquota effettiva e la tabella a cascata con ogni trattenuta e ogni bonus, dal lordo al netto.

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
 − Addizionale regionale (progressiva o flat a soglie, a seconda della regione)
 − Addizionale comunale (soglia di esenzione configurabile)
 + Trattamento integrativo, se spettante (DL 3/2020)
 + Somma cuneo fiscale esente, se spettante (L. 207/2024, RC ≤ 20.000€)
 = NETTO ANNUO
```

Ogni funzione nello `<script>` di `index.html` porta un commento con l'articolo di legge o la circolare di riferimento. La funzione centrale è `calcolaNetto(input)`: prende RAL, mensilità, contratto, regione e i parametri comunali, e restituisce un oggetto con **tutte** le voci intermedie (è quello che popola la tabella a cascata).

### Regioni coperte

Set curato di 6 regioni, scelto per limitare la ricerca senza sacrificare correttezza (vedi `docs/RICERCA-NORMATIVA.md` §9a per fonti e dettagli):

| Regione | Tipo di calcolo | Aliquota |
|---|---|---|
| Lombardia | progressiva a scaglioni | 1,23% – 1,73% |
| Lazio | flat a soglie (caso speciale, non marginale) | 1,73% / 3,33% |
| Campania | progressiva a scaglioni | 1,73% – 3,33% |
| Veneto | flat | 1,23% |
| Emilia-Romagna | progressiva a scaglioni | 1,33% – 3,33% |
| Piemonte | progressiva a scaglioni | 1,62% – 3,33% |

L'addizionale **comunale** invece di un elenco di comuni usa un campo con override manuale: due input numerici (aliquota % e soglia di esenzione €), precompilati con i valori di Milano (0,8% / 23.000€) e modificabili per qualunque altro comune. È la stessa scelta pragmatica adottata dai calcolatori di riferimento analizzati in `STACK-TECNOLOGICO.md`.

## Semplificazioni dichiarate

Il prototipo copre un **caso standard**: dipendente a tempo indeterminato, anno intero, nessun carico di famiglia, nessun altro reddito, anno d'imposta 2026. Nello specifico, **non sono modellati**:

- Il +1% di contributi INPS oltre la prima fascia pensionabile (56.224€) e il massimale contributivo (122.295€) — rilevanti solo per RAL molto alte.
- Detrazioni per carichi di famiglia (art. 12 TUIR) e oneri detraibili (art. 15 TUIR).
- TFR, premi di produttività detassati, imposte sostitutive, regimi impatriati, bonus mamme.
- Le aliquote contributive per contratto pubblico (8,80%) e apprendistato (5,84%) sono valori di riferimento comparativo da calcolatori esistenti, non verificati su fonte primaria con lo stesso rigore del 9,19% privato (fonte INPS/L. 335/1995).

Tutte le assunzioni sono dichiarate anche in pagina (box "assunzioni" nell'hero + disclaimer sopra il footer). Elenco completo: [`docs/RICERCA-NORMATIVA.md`](docs/RICERCA-NORMATIVA.md) §11 e §13.

## Design

Interfaccia fedele al design system Jet HR: palette sabbia/ink a due sfondi, accento lime riservato ai valori positivi, tipografia Plus Jakarta Sans con tracking negativo sui titoli, componenti (input, segmented, tabella, sezione scura, footer) ripresi 1:1 dai token in `jet-hr-design-system.md`.

## Test

Il motore di calcolo esegue automaticamente, a ogni caricamento della pagina, una batteria di casi noti (RAL 20k/30k/35k/50k/60k, coerenza della cascata, calcolabilità di tutte le regioni) confrontati con i valori verificati in `docs/RICERCA-NORMATIVA.md` §12. Apri la console del browser (F12) per vedere l'esito — la tabella si chiama **"Test motore di calcolo RAL→Netto"**.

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
