# Ricerca normativa — Calcolo netto annuale da RAL (Italia, anno d'imposta 2026)

> **Scopo del documento.** Raccogliere e verificare tutte le informazioni normative necessarie a costruire un prototipo che, data una **RAL** (Retribuzione Annua Lorda), calcoli il **netto annuale e mensile** e le **trattenute** (contributi + imposte) di un dipendente.
> **Fonti**: prevalentemente ufficiali (Agenzia delle Entrate, INPS, Regione Lombardia, Comune di Milano, testi di legge). Elenco completo e stato di fact-checking in fondo.
> **Data della ricerca**: 15 agosto 2026 · **Anno d'imposta di riferimento**: 2026.

---

## 1. Perimetro e assunzioni del caso "semplice e standard"

Il dominio (buste paga) è vastissimo. Il prototipo copre un **caso standard**, con le semplificazioni concesse dalla traccia e alcune ulteriori scelte esplicitate:

| Assunzione | Scelta del prototipo |
|---|---|
| Tipo di rapporto | Impiegato, **tempo indeterminato**, full-time |
| Residenza / domicilio fiscale | **Milano** (Regione Lombardia) al 1° gennaio |
| Agevolazioni particolari | **Nessuna** (no impatriati, no bonus mamme, no esoneri speciali) |
| Carichi di famiglia | **Nessuno** (single, no figli/coniuge a carico) → nessuna detrazione art. 12 TUIR |
| Periodo di lavoro | **Anno intero** (365 giorni) → nessun ri-proporzionamento delle detrazioni |
| Mensilità | **13** (default modificabile; alcuni CCNL, es. Commercio, prevedono 14) |
| Base imponibile previdenziale | Semplificata: **≈ RAL** (si ignorano fringe benefit, buoni pasto, straordinari) |
| Altri redditi | Nessuno: **reddito complessivo ≈ reddito da lavoro dipendente** |

> ⚠️ In busta paga reale le addizionali dell'anno N si calcolano sull'imponibile dell'anno N e si versano in acconto/saldo su più mesi. In una **proiezione annuale** semplifichiamo applicando le addizionali sull'imponibile fiscale dell'anno stesso.

---

## 2. Il flusso di calcolo (dal lordo al netto)

```
RAL (lordo annuo)
  └─(1) − Contributi INPS a carico dipendente (9,19%)
        = IMPONIBILE FISCALE (reddito complessivo)
  └─(2) Applica scaglioni IRPEF → IRPEF LORDA
  └─(3) − Detrazione lavoro dipendente (art. 13 TUIR)
        − Ulteriore detrazione "taglio cuneo" (se 20k–40k)
        = IRPEF NETTA (non < 0)
  └─(4) − Addizionale regionale (Lombardia)
        − Addizionale comunale (Milano)
  └─(5) + Trattamento integrativo (ex bonus Renzi, se spettante)
        + Somma "taglio cuneo" esente (se RC ≤ 20k)

NETTO ANNUO = RAL − Contributi − IRPEF netta − Addizionali + Bonus esenti
NETTO MENSILE = Netto annuo / n° mensilità (13 o 14)
TASSE TOTALI  = Contributi + IRPEF netta + Addizionali − Bonus esenti
```

Formula sintetica (usata anche dai calcolatori di riferimento):
`Netto = Lordo − INPS − IRPEF_lorda + Detrazioni + Trattamento_integrativo − Add.regionale − Add.comunale`

---

## 3. Contributi previdenziali INPS (a carico del dipendente)

**Aliquota IVS (Invalidità, Vecchiaia, Superstiti) — FPLD settore privato:**

| A carico | Aliquota |
|---|---|
| **Dipendente** | **9,19%** |
| Datore di lavoro | 23,81% |
| **Totale IVS** | 33,00% |

- Base normativa: L. 335/1995. La quota del lavoratore è trattenuta in busta paga (diritto di rivalsa del datore).
- **Base di calcolo**: retribuzione imponibile previdenziale (comprende 13ª/14ª, straordinari, indennità; esclusi rimborsi spese e buoni pasto entro i limiti). Nel prototipo semplifichiamo con **base ≈ RAL**.

**Parametri 2026 (circolare INPS n. 27 dell'11/03/2026 e n. 6 del 30/01/2026):**

| Parametro 2026 | Valore | Effetto |
|---|---|---|
| Prima fascia di retribuzione pensionabile | **56.224,00 €** | Sulla parte **eccedente** si aggiunge **+1%** a carico del dipendente (art. 3-ter DL 384/1992, L. 438/1992) |
| Massimale contributivo (L. 335/95) | **122.295,00 €** | Oltre non si versano ulteriori contributi IVS (applicabile ai "nuovi iscritti" post 1996) |
| Minimale giornaliero | 58,13 € | Soglia minima retribuzione |

> **Scelta prototipo**: modellare il **9,19% flat** come caso base; il **+1% oltre 56.224 €** e il **massimale 122.295 €** sono raffinamenti che incidono solo su RAL alte e possono essere inclusi nel motore di calcolo per correttezza (attivabili/documentati).

---

## 4. Imponibile fiscale (reddito complessivo)

```
Imponibile fiscale = RAL − Contributi INPS dipendente
```
L'IRPEF **non** si calcola sulla RAL ma sull'imponibile (lordo al netto dei contributi previdenziali). Nel caso standard, **reddito complessivo ≈ imponibile fiscale** (nessun altro reddito, abitazione principale esclusa per legge).

---

## 5. IRPEF lorda — scaglioni e aliquote 2026

Riforma a **3 scaglioni** (D.Lgs. 216/2023, resa strutturale). **Legge di Bilancio 2026 (L. 30/12/2025 n. 199)**: la seconda aliquota scende dal **35% al 33%** con effetto sull'anno d'imposta **2026**.

| Scaglione di reddito imponibile | Aliquota 2026 | Imposta cumulata |
|---|---|---|
| fino a 28.000 € | **23%** | 23% dell'importo |
| oltre 28.000 e fino a 50.000 € | **33%** | 6.440 € + 33% sulla parte oltre 28.000 |
| oltre 50.000 € | **43%** | 13.700 € + 43% sulla parte oltre 50.000 |

- Calcolo **progressivo per scaglioni** (non aliquota unica sull'intero reddito).
- **No tax area** fino a 8.500 € (di fatto azzerata dalle detrazioni).
- Redditi > 200.000 €: meccanismo di "sterilizzazione" del beneficio (L. 199/2025, commi 3-4) → **fuori scope** del prototipo.

> ⚠️ **Trappola da evitare**: i modelli 730/2026 e Redditi PF 2026 riguardano i **redditi 2025** e riportano ancora il **35%**. Poiché il prototipo proietta un netto **2026**, si usa correttamente il **33%**.

---

## 6. Detrazioni per lavoro dipendente (art. 13, comma 1, TUIR)

Riducono l'IRPEF lorda; decrescono al crescere del reddito complessivo (RC). Importo base innalzato a **1.955 €** dalla L. 207/2024.

| Reddito complessivo (RC) | Detrazione annua |
|---|---|
| RC ≤ 15.000 € | **1.955 €** (minimo garantito 690 €; 1.380 € se tempo determinato) |
| 15.000 < RC ≤ 28.000 € | **1.910 + 1.190 × (28.000 − RC) / 13.000** |
| 28.000 < RC ≤ 50.000 € | **1.910 × (50.000 − RC) / 22.000** |
| RC > 50.000 € | **0** |

- **Maggiorazione +65 €** (art. 13, comma 1.1 TUIR) se **25.000 < RC ≤ 35.000 €**.
- Rapportata ai giorni di lavoro nell'anno (nel caso standard = anno intero).
- Regola tecnica: i rapporti si assumono alle prime **4 cifre decimali** (comma 6).

---

## 7. "Taglio del cuneo fiscale" (L. 207/2024, art. 1, commi 4–9 — strutturale)

Dal 2025 il vecchio taglio **contributivo** è sostituito da due misure **fiscali** alternative in base al reddito. Spetta ai soli titolari di reddito di **lavoro dipendente ex art. 49 TUIR** (esclusi pensionati e assimilati art. 50).

### 7a. Somma integrativa esente (comma 4) — se RC ≤ 20.000 €
Somma **che non concorre al reddito** (esente), calcolata come **% del reddito di lavoro dipendente**:

| Reddito di lavoro dipendente | Percentuale |
|---|---|
| ≤ 8.500 € | **7,1%** |
| 8.501 – 15.000 € | **5,3%** |
| oltre 15.000 € (fino a RC 20.000) | **4,8%** |

> Ai soli fini della soglia, il reddito è **rapportato all'intero anno** (comma 5).

### 7b. Ulteriore detrazione (comma 6) — se 20.000 < RC ≤ 40.000 €
Detrazione **dall'imposta lorda**:

| Reddito complessivo | Ulteriore detrazione |
|---|---|
| 20.000 < RC ≤ 32.000 € | **1.000 €** |
| 32.000 < RC ≤ 40.000 € | **1.000 × (40.000 − RC) / 8.000** |
| RC > 40.000 € | **0** |

*Esempio: RC = 36.000 → 1.000 × (40.000 − 36.000)/8.000 = 500 €.*

Le due misure (7a e 7b) sono **mutuamente esclusive** (dipendono dalla fascia di RC).

---

## 8. Trattamento integrativo (ex "bonus Renzi 100 €", DL 3/2020 · L. 21/2020)

Somma **esente** erogata in busta paga:

| Reddito complessivo | Trattamento integrativo |
|---|---|
| RC ≤ 15.000 € | **1.200 €/anno**, *solo se* imposta lorda > (detrazione art. 13 − 75 €) |
| 15.000 < RC ≤ 28.000 € | Spetta (max 1.200 €) **solo se** la somma di specifiche detrazioni (art. 12, 13, oneri) **supera** l'imposta lorda |
| RC > 28.000 € | **0** |

> **Nota pratica (caso standard, senza carichi/mutuo):** nella fascia 15.000–28.000 € la condizione "somma detrazioni > imposta lorda" **di norma NON è soddisfatta**, quindi il trattamento integrativo risulta **0**. Confermato dai calcolatori di riferimento (es. RAL 30.000 → trattamento integrativo non spettante).

---

## 9. Addizionali locali

### 9a. Addizionale regionale IRPEF — **Lombardia** (art. 72 L.R. 10/2003, agg. L.R. 5/2022)
Progressiva **per scaglioni**, sul reddito imponibile:

| Scaglione | Aliquota |
|---|---|
| fino a 15.000 € | **1,23%** |
| oltre 15.000 e fino a 28.000 € | **1,58%** |
| oltre 28.000 e fino a 50.000 € | **1,72%** |
| oltre 50.000 € | **1,73%** |

> ⚠️ Va applicata **a scaglioni** (non aliquota unica). Molti calcolatori online applicano erroneamente la sola prima aliquota: il prototipo la calcola correttamente per fasce.

### 9a-bis. Addizionale regionale IRPEF — set curato aggiuntivo (5 regioni, anno d'imposta 2026)

Ricerca aggiuntiva richiesta dal piano di build per rendere la regione un input configurabile. Ogni valore incrociato tra il portale del Dipartimento delle Finanze del MEF (finanze.gov.it) e la fonte normativa regionale primaria; confidenza **alta** su tutte e cinque.

**Campania** — progressiva a scaglioni (L.R. 4/2014, agg. L.R. 7/2022, vigente 2026):

| Scaglione | Aliquota |
|---|---|
| fino a 15.000 € | **1,73%** |
| oltre 15.000 e fino a 28.000 € | **2,96%** |
| oltre 28.000 e fino a 50.000 € | **3,20%** |
| oltre 50.000 € | **3,33%** |

**Veneto** — aliquota **unica flat** (nessuna maggiorazione rispetto alla base statale), L.R. 19/2005 art.1 c.5 agg. L.R. 30/2022:

| Scaglione | Aliquota |
|---|---|
| qualunque imponibile | **1,23%** |

**Emilia-Romagna** — progressiva a scaglioni (L.R. 1/2025, agg. L.R. 9/2025; la fascia 28-50k è in riduzione triennale, 2,78% per il 2026):

| Scaglione | Aliquota |
|---|---|
| fino a 15.000 € | **1,33%** |
| oltre 15.000 e fino a 28.000 € | **1,93%** |
| oltre 28.000 e fino a 50.000 € | **2,78%** |
| oltre 50.000 € | **3,33%** |

**Piemonte** — progressiva a scaglioni (L.R. 4/2022, agg. L.R. 16/2025, valide 2026-2027):

| Scaglione | Aliquota |
|---|---|
| fino a 15.000 € | **1,62%** |
| oltre 15.000 e fino a 28.000 € | **2,68%** |
| oltre 28.000 e fino a 50.000 € | **3,31%** |
| oltre 50.000 € | **3,33%** |

**Lazio** — ⚠️ **caso speciale, non a scaglioni marginali** (L.R. Lazio 20/2025 art. 2, anno d'imposta 2026). Per redditi imponibili **≤ 28.000 €** si applica un'aliquota **unica e flat dell'1,73% sull'intero imponibile** (non un calcolo marginale a fasce). Per redditi **> 28.000 €** l'aliquota flat sale al **3,33%**, con una **detrazione fissa di 60 €** per chi ha imponibile tra 28.001 € e 30.000 € (a parziale smorzamento del salto alla soglia); oltre 30.000 € si applica il 3,33% pieno senza detrazione. Il "salto" residuo alle soglie è normativo (non un errore di arrotondamento del prototipo).

| Fascia di imponibile | Aliquota flat | Detrazione fissa |
|---|---|---|
| fino a 28.000 € | **1,73%** | — |
| oltre 28.000 e fino a 30.000 € | **3,33%** | **− 60 €** |
| oltre 30.000 € | **3,33%** | — |

### 9b. Addizionale comunale IRPEF — **Milano** (Delibera C.C. n. 36/2013)
- **Aliquota unica 0,8%** sull'imponibile.
- **Esenzione totale** se il reddito imponibile IRPEF ≤ **23.000 €**.
- L'esenzione è una **soglia**, non una franchigia: superati i 23.000 €, l'aliquota si applica sull'**intero** imponibile.

---

## 10. IRPEF netta e composizione del netto

```
IRPEF netta = IRPEF lorda − Detrazione art.13 − Ulteriore detrazione cuneo   (minimo 0)

Netto annuo = RAL
            − Contributi INPS
            − IRPEF netta
            − Addizionale regionale
            − Addizionale comunale
            + Trattamento integrativo (esente)
            + Somma cuneo esente comma 4 (esente)

Netto mensile = Netto annuo / mensilità (13 o 14)
Tasse totali  = Contributi + IRPEF netta + Addizionali (− bonus esenti)
```
Se le detrazioni superano l'IRPEF lorda, l'IRPEF netta è **azzerata** (non diventa negativa); l'eventuale "incapienza" può attivare il trattamento integrativo secondo le regole §8.

---

## 11. Algoritmo completo (pseudocodice)

```text
INPUT: RAL, regione=Lombardia, comune=Milano, mensilità=13

1. contributi   = RAL * 0.0919
   (opz.) se RAL > 56224: contributi += (min(RAL,122295) − 56224) * 0.01
2. imponibile   = RAL − contributi            # ≈ reddito complessivo (RC)

3. irpef_lorda  = scaglioni(imponibile)        # 23% / 33% / 43%

4. detr_dip     = detrazione_art13(RC)          # tabella §6, +65 se 25k<RC≤35k
   detr_cuneo   = ulteriore_detrazione(RC)      # 1.000 o décalage, §7b (solo 20k<RC≤40k)
   irpef_netta  = max(0, irpef_lorda − detr_dip − detr_cuneo)

5. add_reg      = addizionale_lombardia(imponibile)   # progressiva §9a
   add_com      = (imponibile > 23000) ? imponibile*0.008 : 0   # §9b

6. bonus_esente = 0
   se RC ≤ 20000: bonus_esente += somma_cuneo_comma4(RC)   # §7a
   tratt_integr = trattamento_integrativo(RC, irpef_lorda, detr_dip)  # §8

7. netto_annuo   = RAL − contributi − irpef_netta − add_reg − add_com
                   + bonus_esente + tratt_integr
   netto_mensile = netto_annuo / mensilità
   tasse_totali  = contributi + irpef_netta + add_reg + add_com − bonus_esente − tratt_integr
```

---

## 12. Esempio verificato — RAL 30.000 € (Milano, 13 mensilità, single)

| Voce | Calcolo | Importo |
|---|---|---|
| RAL | — | 30.000,00 € |
| − Contributi INPS | 30.000 × 9,19% | − 2.757,00 € |
| **= Imponibile fiscale (RC)** | | **27.243,00 €** |
| IRPEF lorda | 27.243 × 23% (tutto nel 1° scaglione) | 6.265,89 € |
| − Detrazione lavoro dip. | 1.910 + 1.190×(28.000−27.243)/13.000 + 65 | − 2.044,29 € |
| − Ulteriore detrazione cuneo | fascia 20k–32k → fissa | − 1.000,00 € |
| **= IRPEF netta** | max(0; 6.265,89 − 3.044,29) | **3.221,60 €** |
| − Addizionale regionale Lombardia | 15.000×1,23% + 12.243×1,58% | − 377,94 € |
| − Addizionale comunale Milano | 27.243 × 0,8% (imponibile > 23.000) | − 217,94 € |
| Trattamento integrativo | fascia 15k–28k, condizione non soddisfatta | 0,00 € |
| **NETTO ANNUO** | 30.000 − 2.757 − 3.221,60 − 377,94 − 217,94 | **≈ 23.425,52 €** |
| **NETTO MENSILE (÷13)** | | **≈ 1.802 €** |
| **Totale trattenute** | 2.757 + 3.221,60 + 377,94 + 217,94 | ≈ 6.574 € |

> Il risultato è coerente (±1%) con i principali calcolatori online 2026 per RAL 30.000 a Milano. Le piccole differenze tra strumenti dipendono da: inclusione o meno della maggiorazione +65 €, applicazione progressiva vs. flat dell'addizionale regionale, arrotondamenti. Il prototipo adotta le scelte **normativamente corrette** (progressiva + maggiorazione).

---

## 13. Semplificazioni dichiarate e casi fuori scope (da discutere in interview)

- Base imponibile previdenziale ≈ RAL (ignora fringe benefit, buoni pasto, welfare, straordinari).
- Reddito complessivo ≈ reddito da lavoro dipendente (nessun altro reddito, no abitazione principale).
- Addizionali proiettate sull'imponibile dell'anno stesso (in busta paga: acconto/saldo su anno precedente/corrente).
- Non modellati: carichi di famiglia (art. 12), detrazioni per oneri (art. 15), TFR, premi di produttività detassati, imposte sostitutive L. 199/2026 (5% aumenti contrattuali, 15% lavoro notturno/festivo), regimi impatriati, bonus mamme, sterilizzazione redditi > 200.000 €, addizionale +1% e massimale INPS (opzionali).
- CCNL e n° mensilità: default 13, ma varia per contratto.

---

## 14. Fonti e stato del fact-checking

| Tema | Fonte principale (ufficiale) | Riscontro |
|---|---|---|
| Scaglioni IRPEF 2026 (23/33/43%) | Agenzia delle Entrate — "Aliquote e calcolo IRPEF"; L. 199/2025 art. 1 c. 3-4; Circolare AdE n. 2 del 24/02/2026 | ✅ confermato da ≥3 fonti |
| Aliquota INPS dipendente 9,19% | INPS — "Aliquote contributive"; L. 335/1995 | ✅ confermato |
| Massimale 122.295 € e 1ª fascia 56.224 € (2026) | INPS Circolare n. 27 dell'11/03/2026 | ✅ confermato (fonte primaria) |
| Detrazioni art. 13 TUIR (1.955 / formule) | Testo art. 13 TUIR; Circolare AdE n. 4/E del 16/05/2025; Ipsoa | ✅ confermato |
| Taglio cuneo commi 4 e 6 (%; 1.000 €; décalage) | **Testo L. 207/2024** art. 1 cc. 4-6; NoiPA/MEF; Circolare AdE 4/E 2025 | ✅ confermato (fonte primaria di legge) |
| Trattamento integrativo (1.200 €; −75 €) | DL 3/2020 · L. 21/2020; Circolare AdE 4/E 2025 | ✅ confermato |
| Addizionale regionale Lombardia (1,23–1,73%) | Regione Lombardia — L.R. 10/2003 art. 72 (agg. L.R. 5/2022); MEF Dip. Finanze cod. reg. 10 | ✅ confermato (fonte primaria) |
| Addizionale comunale Milano (0,8%; esenzione 23.000) | Comune di Milano — pagina tributi; Delibera C.C. 36/2013 | ✅ confermato (fonte primaria) |
| Addizionale regionale Campania (1,73–3,33%) | L.R. Campania 4/2014, agg. L.R. 7/2022; MEF Dip. Finanze cod. reg. 05; entrate.regione.campania.it | ✅ confermato (fonte primaria) |
| Addizionale regionale Veneto (1,23% flat) | Regione Veneto — pagina tributi; L.R. 19/2005 art.1 c.5, agg. L.R. 30/2022; MEF cod. reg. 21 | ✅ confermato (fonte primaria) |
| Addizionale regionale Emilia-Romagna (1,33–3,33%) | Regione Emilia-Romagna — portale tributi; L.R. 1/2025, agg. L.R. 9/2025; MEF cod. reg. 06 | ✅ confermato (fonte primaria) |
| Addizionale regionale Piemonte (1,62–3,33%) | Regione Piemonte — portale tributi; L.R. 4/2022, agg. L.R. 16/2025; MEF cod. reg. 13 | ✅ confermato (fonte primaria) |
| Addizionale regionale Lazio (1,73% / 3,33% flat a soglie) | Regione Lazio — PDF ufficiale "Addizionale regionale 2026"; L.R. Lazio 20/2025 art. 2; MEF cod. reg. 08 | ✅ confermato (fonte primaria) |

**Metodo di verifica**: ogni parametro numerico è stato confrontato tra almeno una fonte ufficiale (legge/circolare/ente) e uno o più calcolatori indipendenti aggiornati al 2026; i valori 2026 (aliquota 33%, massimali INPS) sono stati presi dalle circolari primarie più recenti per evitare l'errore comune di usare i valori 2025 (35%).
