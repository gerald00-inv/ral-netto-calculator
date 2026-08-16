# Ricerca normativa — Calcolo netto annuale da RAL (Italia, anno d'imposta 2026)

> **Scopo del documento.** Raccogliere e verificare tutte le informazioni normative necessarie a costruire un prototipo che, data una **RAL** (Retribuzione Annua Lorda), calcoli il **netto annuale e mensile** e le **trattenute** (contributi + imposte) di un dipendente.
> **Fonti**: prevalentemente ufficiali (Agenzia delle Entrate, INPS, Regione Lombardia, Comune di Milano, testi di legge). Elenco completo e stato di fact-checking in fondo.
> **Data della ricerca**: 15 agosto 2026 · **Anno d'imposta di riferimento**: 2026.

---

## 1. Perimetro e assunzioni del caso "semplice e standard"

Il dominio (buste paga) è vastissimo. Il prototipo copre un **caso standard**, con le semplificazioni concesse dalla traccia e alcune ulteriori scelte esplicitate:

| Assunzione | Scelta del prototipo |
|---|---|
| Tipo di rapporto | Impiegato, full-time; **durata del contratto configurabile** (tempo indeterminato di default, o determinato — vedi §6-bis) |
| Residenza / domicilio fiscale | **Milano** (Regione Lombardia) al 1° gennaio, configurabile (vedi §9a-§9b) |
| Agevolazioni particolari | **Nessuna** (no impatriati, no bonus mamme, no esoneri speciali) |
| Carichi di famiglia | **Nessuno** (single, no figli/coniuge a carico) → nessuna detrazione art. 12 TUIR |
| Periodo di lavoro | **Configurabile** (1-12 mesi nell'anno, 12 di default = anno intero) — vedi §6-bis per il meccanismo di ri-proporzionamento |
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

## 6-bis. Periodo di lavoro parziale nell'anno e durata del contratto

Estensione su richiesta esplicita del referente (2026-08-16): oltre al caso standard "anno intero", il prototipo supporta un **periodo lavorato inferiore a 12 mesi** e distingue **tempo determinato / indeterminato**. Con il periodo pieno (12/12, default) il risultato è identico, voce per voce, alla versione precedente di questa estensione — è un'aggiunta, non una modifica del caso base.

**Principio generale**: la RAL è sempre una **retribuzione annualizzata** (il tasso a cui il contratto paga, non necessariamente quanto si è effettivamente percepito). Con un periodo di lavoro di N mesi su 12, il lordo realmente percepito nel periodo è `RAL × N/12`. Contributi INPS, imponibile fiscale, IRPEF lorda e addizionali regionali/comunali si calcolano su questo importo realmente percepito (non sulla RAL annualizzata) — esattamente come farebbe un cedolino per un rapporto di lavoro effettivamente durato N mesi, senza altri redditi nell'anno.

**Perché "tempo determinato" può cambiare il risultato**: la detrazione lavoro dipendente (§6) è "rapportata al periodo di lavoro nell'anno" — cioè il suo importo pieno (1.955€ o la formula per RC più alti) viene moltiplicato per N/12. Il **minimo garantito** (690€, o **1.380€ se tempo determinato**) è invece un **pavimento fisso, NON proporzionato al periodo**: esiste proprio per garantire un beneficio minimo dignitoso a chi lavora periodi brevi, che altrimenti — proporzionando linearmente anche il minimo — sarebbe quasi azzerato. Poiché il tempo determinato è strutturalmente più esposto a contratti brevi, il legislatore gli riserva un pavimento più alto (1.380€ contro 690€). Con l'assunzione "anno intero" (periodo=12/12) questo pavimento non incide mai, perché l'importo proporzionato (1.955€ intero) è sempre superiore a entrambi i pavimenti — è per questo che, prima di questa estensione, tempo determinato/indeterminato non avevano alcun effetto sul calcolo.

**Ragguaglio ad anno per il taglio del cuneo fiscale (comma 4, §7a)**: la norma stabilisce esplicitamente che, "ai soli fini della soglia" dei 20.000€, il reddito va **rapportato all'intero anno** anche se il periodo lavorato è più corto (art. 1 c. 5, L. 207/2024) — una misura anti-abuso per evitare che un periodo cortissimo ad alta paga (es. 1 mese a 100.000€/anno) risulti "a basso reddito" solo perché il reddito realmente percepito in quell'unico mese è piccolo. Il prototipo applica questo ragguaglio: il reddito realmente percepito viene diviso per la frazione d'anno lavorata per verificare l'idoneità, ma l'importo del bonus (se spettante) si calcola sul reddito realmente percepito, non su quello ragguagliato.

**Altri bonus del cuneo fiscale** (ulteriore detrazione comma 6, trattamento integrativo DL 3/2020): per coerenza con la detrazione principale, il prototipo li tratta come rapportati al periodo lavorato (moltiplicati per N/12), usando il reddito realmente percepito (non ragguagliato) per determinare la fascia/formula applicabile. **Semplificazione dichiarata**: a differenza del comma 4/5, non è stata reperita una fonte primaria esplicita che disciplini il rapportamento di questi specifici bonus per periodi parziali — il trattamento adottato è un'estensione per analogia del principio generale "detrazioni/bonus rapportati al periodo di lavoro", non una certezza legale verificata articolo per articolo.

**Mensilità**: con un periodo parziale, anche le mensilità (12/13/14) maturano proporzionalmente al periodo lavorato (es. 6 mesi su un contratto a 13 mensilità ≈ 6,5 mensilità effettive) — usate come divisore per il netto mensile.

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

### 9a. Addizionale regionale IRPEF — meccanismo generale: MARGINALE o FLAT?

Scoperta cruciale emersa durante lo sviluppo, in due tempi (non evidente dalla sola lettura delle tabelle di aliquote): l'addizionale regionale IRPEF **non usa un meccanismo di calcolo uniforme su tutto il territorio nazionale**, e soprattutto **il meccanismo è cambiato nel tempo**. Quando una regione applica aliquote differenziate per scaglioni di reddito, ci sono due possibilità:

1. **Marginale/progressivo** — come l'IRPEF nazionale: ogni fascia di reddito paga solo la propria aliquota sulla quota che vi rientra.
2. **Flat per scaglione** — si individua la fascia di appartenenza del reddito complessivo e la SUA aliquota si applica sull'**intero** imponibile, non solo sulla parte eccedente. Genera un "salto" di importo alle soglie.

**Prima scoperta**: istruzioni ufficiali dell'Agenzia delle Entrate, Modello Unico 2008 (quadro RV, anno d'imposta **2007**), che riportano esplicitamente, regione per regione, quale meccanismo si applicava allora. Nel 2007 **solo Lombardia e Marche** usavano la formula marginale esplicita ("185,92 + 1,30% sulla parte che eccede 15.493,71"); tutte le altre regioni con scaglioni (**Emilia-Romagna, Liguria, Piemonte, Umbria, Veneto**) usavano la frase esplicita "*l'aliquota... si applica sull'intero ammontare di reddito e non solo sulla parte che eccede [soglia]*" — cioè flat.

**Seconda scoperta, decisiva**: il **D.Lgs. 6 maggio 2011, n. 68**, art. 6 comma 4, dispone che le regioni, se adottano aliquote differenziate, devono renderle "*diversificate e crescenti*" in corrispondenza dei medesimi scaglioni dell'IRPEF nazionale, "*per assicurare la razionalità del sistema tributario nel suo complesso e la salvaguardia dei criteri di progressività*". Questo vincolo, pienamente operativo dal periodo d'imposta **2015**, ha reso di fatto illegittimo il vecchio meccanismo flat (che produce "scaloni" alle soglie, in contrasto con la progressività) e ha costretto le regioni al meccanismo marginale. Prova diretta della transizione storica: la pagina ufficiale della Regione Emilia-Romagna riporta l'intero storico delle aliquote e conferma che la frase "sull'intero reddito imponibile" si applicava fino al 2014, per poi scomparire dal 2015 in poi (dopo aver citato lo stesso art. 6 D.Lgs. 68/2011). Il Piemonte conferma lo stesso passaggio: un documento ufficiale regionale del 2026 mostra oggi una formula marginale esplicita ("€591,40 + 3,31% sulla parte eccedente €28.000"), diversa da quella flat del 2007.

**Conseguenza**: nel 2026, la stragrande maggioranza delle regioni usa il calcolo **marginale**. Restano solo due eccezioni verificate, entrambe con una **clausola di favore esplicita** che deroga al marginale ordinario per i redditi più bassi: **Lazio** e **Umbria** (flat sotto una soglia, poi marginale). Valle d'Aosta e Provincia di Trento hanno invece un'esenzione totale sotto soglia (non una deroga al meccanismo sopra soglia).

Questa distinzione è stata verificata anche con un confronto numerico esterno indipendente per il Lazio (vedi §9a-quater): un secondo calcolatore online ha prodotto un valore coerente con la lettura marginale, permettendo di correggere un errore di implementazione iniziale (che a sua volta ha innescato la ricerca che ha portato a questa scoperta più ampia).

### 9a-bis. Lombardia — dettaglio (regione di riferimento, art. 72 L.R. 10/2003, agg. L.R. 5/2022)

**Marginale**, confermato dalla fonte AdE 2007 e mai cambiato da allora. Sul reddito imponibile:

| Scaglione | Aliquota |
|---|---|
| fino a 15.000 € | **1,23%** |
| oltre 15.000 e fino a 28.000 € | **1,58%** |
| oltre 28.000 e fino a 50.000 € | **1,72%** |
| oltre 50.000 € | **1,73%** |

> ⚠️ Va applicata **a scaglioni marginali** (non aliquota unica flat). Il worked example RAL 30.000 → 377,94€ di addizionale regionale (§12) usa questo calcolo.

### 9a-ter. Le altre 19 regioni e le 2 province autonome (anno d'imposta 2026)

Ogni valore incrociato tra il portale del Dipartimento delle Finanze del MEF (finanze.gov.it), la normativa regionale/provinciale primaria e, per il meccanismo, documenti ufficiali regionali aggiornati (non solo la tabella AdE 2007, superata dal 2015 come spiegato sopra).

| Regione / Provincia | Meccanismo | Scaglioni e aliquote | Fonte normativa | Confidenza sul meccanismo |
|---|---|---|---|---|
| **Marche** | marginale | ≤15k 1,23% / 15-28k 1,53% / 28-50k 1,70% / >50k 1,73% | L.R. 5/2022 | Molto alta — documento ufficiale regionale con formula esplicita ("184,5 + 1,53% sulla parte eccedente 15.000") |
| Campania | marginale | ≤15k 1,73% / 15-28k 2,96% / 28-50k 3,20% / >50k 3,33% | L.R. 4/2014, agg. L.R. 7/2022 | Media-alta — quadro giuridico D.Lgs. 68/2011 + fonte secondaria |
| Veneto | marginale (aliquota unica: irrilevante) | 1,23% su tutto il reddito | L.R. 19/2005, agg. L.R. 30/2022 | N/A — un solo scaglione |
| Emilia-Romagna | marginale (era flat fino al 2014) | ≤15k 1,33% / 15-28k 1,93% / 28-50k 2,78%* / >50k 3,33% | L.R. 1/2025, agg. L.R. 9/2025 | Molto alta — pagina storica ufficiale regionale documenta il passaggio dal 2015 (*fascia 28-50k in riduzione triennale, 2,78% per il 2026) |
| Piemonte | marginale (era flat nel 2007) | ≤15k 1,62% / 15-28k 2,68% / 28-50k 3,31% / >50k 3,33% | L.R. 4/2022, agg. L.R. 16/2025 (2026-2027) | Molto alta — tabella ufficiale regionale 2026-2027 con formula marginale esplicita |
| Abruzzo | marginale (inferito) | ≤28k 1,67% / 28-50k 2,87% / >50k 3,33% | L.R. 44/2006, agg. L.R. 9/2025 | Media — nessuna formula esplicita reperita; scaglioni introdotti solo nel 2025, quindi nati già sotto il vincolo del 2011 |
| Molise | marginale | ≤15k 2,03% / 15-28k 2,23% / >28k 3,63% | L.R. 5/2023 + maggiorazione piano di rientro sanitario (giu. 2026, +0,30 punti) | Alta — tabella ufficiale AdE con formula esplicita; media-alta sulla tempistica d'applicazione in busta paga nel 2026 |
| Basilicata | marginale (aliquota unica: irrilevante) | 1,23% su tutto il reddito | art. 6 D.Lgs. 68/2011 | N/A — un solo scaglione; media sulla stabilità del dato (proposta di aumento IRPEF/IRAP inviata al MEF il 15/4/2026, non ancora recepita) |
| Calabria | marginale (aliquota unica: irrilevante) | 1,73% su tutto il reddito | L.R. 30/2002, agg. L.R. 1/2006 + D.L. 216/2011 | N/A — un solo scaglione |
| Friuli-Venezia Giulia | marginale (rivisto) | ≤15k 0,70% / >15k 1,23% | L.R. 14/2012 art.1 c.5 | Media — un testo regionale isolato citava "sull'intero importo", ma risale al 2012 (pre-2015): stesso pattern di Emilia-Romagna/Piemonte, trattato per coerenza come marginale |
| Liguria | marginale (rivisto) | ≤28k 1,23% / 28-50k 3,18% / >50k 3,23% | L.R. 17/2024, agg. L.R. 3/2025 | Media — nessuna formula esplicita aggiornata reperita, marginale per coerenza col quadro post-2015 |
| Puglia | marginale | ≤15k 1,33% / 15-28k 2,13% / 28-50k 3,23% / >50k 3,33% | Decreto Commissario ad acta n. 3/2026, L.R. 40/2015 | Alta — tabella ufficiale AdE con formula esplicita (aliquote di un anno diverso, meccanismo stabile) |
| Sardegna | marginale (aliquota unica: irrilevante) | 1,23% su tutto il reddito | L.R. 48/2018, agg. L.R. 13/2022 | N/A — un solo scaglione |
| Sicilia | marginale (aliquota unica: irrilevante) | 1,23% su tutto il reddito | L.R. 12/2007, agg. L.R. 15/2017 | N/A — un solo scaglione |
| Toscana | marginale | ≤15k 1,42% / 15-28k 1,43% / 28-50k 3,32% / >50k 3,33% | L.R. 48/2023 | Alta — pagina ufficiale regionale ("l'aliquota si applica separatamente a ciascuna fascia") + esempio numerico coerente |
| Umbria | **flat sotto soglia, poi marginale** (caso speciale) | ≤28k 1,23% flat; oltre, marginale su 1,73%/3,02%/3,12%/3,33% **− 150€** tra 28k e 50k | L.R. 2/2025 art. 1 | Alta (aliquote), media (applicabilità della clausola di esenzione maggiorazione — vedi nota) |
| Valle d'Aosta | esenzione sotto soglia, poi flat | ≤15k esente (0%); >15k 1,23% sull'intero reddito | L.R. 29/2025 | Alta — un solo scaglione sopra soglia, non riguardato dal vincolo di marginalità (che si applica a scaglioni multipli) |
| Provincia di Trento | esenzione sotto soglia (deduzione di base), poi marginale | ≤30k: 0€ (deduzione di base 30.000€ dalla base imponibile); >30k: marginale su 1,23%/1,73% | L.P. 13/2019, agg. L.P. 11/2025 | Media — meccanismo sopra soglia trattato come marginale per coerenza, non verificato specificamente per la provincia autonoma |
| Provincia di Bolzano | marginale con detrazione fissa | marginale su 1,23%/1,73%, con detrazione fissa di 430,50€ per imponibile ≤90.000€ | L.P. 9/1998 art. 21/sexiesdecies | Media — idem sopra; semplificazione dichiarata sulla riduzione proporzionale della quota oltre 50k (non modellata) |

**Nota sulla Umbria**: la legge prevede che le maggiorazioni sui primi due scaglioni non si applichino se il reddito imponibile complessivo è ≤28.000€ — in tal caso resta la sola aliquota base 1,23% (flat sull'intero reddito), invece delle aliquote piene 1,73%/3,02%. Oltre 28.000€, si applicano le aliquote piene con calcolo marginale (coerente col quadro generale), con una detrazione fissa di 150€ per chi ha imponibile tra 28.001€ e 50.000€. Il prototipo implementa questa lettura; è dichiarata come non ulteriormente verificata oltre la fonte di legge primaria.

### 9a-quater. Lazio — caso speciale ibrido (verificato su PDF ufficiale)

L.R. Lazio 20/2025 art. 2, anno d'imposta 2026; testo: *"per i soggetti con un reddito imponibile... fino a 28.000,00 euro, l'aliquota... è determinata in misura pari all'1,73%"*.

- **Reddito imponibile ≤ 28.000 €**: aliquota **unica e flat dell'1,73% sull'intero imponibile** (non un calcolo marginale a scaglioni — è una clausola di favore esplicita, non l'applicazione ordinaria).
- **Reddito imponibile > 28.000 €**: il testo non estende oltre quella soglia il trattamento flat. Si torna alla tabella ordinaria **a scaglioni marginali** (come l'IRPEF nazionale): primi 15.000 € al 1,73%, eccedenza al 3,33%. Per chi ha imponibile **tra 28.001 € e 30.000 €** è prevista una **detrazione fissa di 60 €** (art. 2 c. 3 L.R. 20/2025) a parziale smorzamento del gradino tra il regime flat e quello marginale.

| Fascia di imponibile | Meccanismo | Aliquota |
|---|---|---|
| fino a 28.000 € | flat sull'intero imponibile | **1,73%** |
| oltre 28.000 e fino a 30.000 € | marginale (15.000€ a 1,73% + eccedenza a 3,33%) **− 60 €** | — |
| oltre 30.000 € | marginale (15.000€ a 1,73% + eccedenza a 3,33%) | — |

> ⚠️ **Errore corretto durante lo sviluppo**: una prima versione del prototipo applicava erroneamente il 3,33% flat sull'**intero** imponibile anche oltre i 28.000 €, generando un'addizionale troppo alta (es. 1.058 € invece di 818 € per un imponibile di 31.783,50 €). L'errore è stato individuato confrontando l'output con un secondo calcolatore online indipendente (RAL 35.000 €, Lazio → l'altro strumento indicava un'addizionale regionale di circa 818 €) e risolto rileggendo il PDF ufficiale della Regione Lazio, che limita esplicitamente il trattamento flat ai soli redditi fino a 28.000 €. Il valore corretto (818,39 €) coincide con il calcolo marginale sopra la soglia, confermando la lettura. Questo stesso episodio ha portato a scoprire e correggere la distinzione marginale/flat per tutte le altre regioni (§9a).

### 9b. Addizionale comunale IRPEF — meccanismo e comuni coperti

**Conferma normativa**: ogni comune italiano (quasi 7.900) delibera **autonomamente** la propria aliquota di addizionale comunale IRPEF, entro un tetto di legge dello **0,8%** (0,9% solo per Roma Capitale dal 2011; i comuni in dissesto o piano di riequilibrio finanziario pluriennale possono derogare fino a +0,4 punti), con facoltà di introdurre una propria soglia di esenzione dal 2007 (fonte: Dipartimento delle Finanze MEF, pagina "Disciplina del tributo" — D.Lgs. 360/1998 art. 1). L'esenzione è una **soglia, non una franchigia**: superata, l'aliquota si applica sull'**intero** imponibile, non solo sulla parte eccedente. Questo è un tributo diverso dall'addizionale regionale (disciplinato dal D.Lgs. 360/1998, non dal D.Lgs. 68/2011 di §9a): il vincolo di marginalità del 2015 riguarda solo le regioni, non i comuni, quindi il meccanismo "soglia flat" resta legittimo qui anche se ormai raro per l'addizionale regionale.

Data l'impossibilità pratica di censire quasi 7.900 comuni, il prototipo usa un **set curato di 21 comuni** (un capoluogo per regione + le due province autonome), con override manuale sempre disponibile per qualunque altro comune. Fonti incrociate: portale MEF, bozza elenco annuale addizionale comunale dell'Agenzia delle Entrate (versione 24/03/2026), siti istituzionali comunali.

| Comune (Regione/Provincia) | Aliquota | Soglia esenzione | Note |
|---|---|---|---|
| **Milano** (Lombardia, default) | 0,8% | 23.000 € | Delibera C.C. 36/2013, confermata 2026 |
| Roma (Lazio) | 0,9% | 14.000 € | Aliquota unica; tetto speciale 0,9% per Roma Capitale (non a scaglioni, DAC 186/2024) |
| Napoli (Campania) | 1% | 12.000 € | Delibera CC 143/2023 |
| Venezia (Veneto) | 0,8% | 10.000 € | — |
| Bologna (Emilia-Romagna) | 0,8% | 15.000 € | — |
| Torino (Piemonte) | 0,8%* | 11.790 € | *Il comune applica scaglioni propri fino all'1,2% (deroga per piano di riequilibrio); usata l'aliquota di base come approssimazione |
| L'Aquila (Abruzzo) | 0,6% | 15.000 € | — |
| Potenza (Basilicata) | 0,8%* | — | *Scaglioni propri fino all'1% |
| Catanzaro (Calabria) | 0,8% | — | — |
| Trieste (Friuli-Venezia Giulia) | 0,8% | 12.500 € | — |
| Genova (Liguria) | 1%* | 15.000 € | *Scaglioni propri fino all'1,2% (deroga per piano di riequilibrio) |
| Ancona (Marche) | 0,8% | — | — |
| Campobasso (Molise) | 0,8% | — | — |
| Bari (Puglia) | 0,8% | 15.000 € | — |
| Cagliari (Sardegna) | 0,66%* | 10.000 € | *Scaglioni propri fino allo 0,8% |
| Palermo (Sicilia) | 1,014% | — | Comune in piano di riequilibrio decennale |
| Firenze (Toscana) | 0,2% | 25.000 € | Invariata dal 2014 |
| Perugia (Umbria) | 0,8% | 12.500 € | — |
| Aosta (Valle d'Aosta) | 0,5% | 9.999,99 € | — |
| Trento (Provincia di Trento) | **0%** | — | Nessuna addizionale comunale applicata |
| Bolzano (Provincia di Bolzano) | **0%** | — | Nessuna addizionale comunale applicata |

⚠️ Per i 4 comuni con scaglioni comunali propri (Torino, Genova, Cagliari, Potenza) non sono state reperite con precisione le soglie di passaggio tra fasce: il prototipo usa la loro aliquota di base come approssimazione dichiarata. Per un calcolo di precisione su questi comuni, usare il campo di override manuale.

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

## 12-bis. Confronto con un calcolatore online indipendente

Su richiesta esplicita di verifica, l'output del prototipo è stato confrontato riga per riga con quello di **stipendionettocalcolatore.it** (RAL 30.000€, scenario base senza addizionali):

| Voce | Prototipo | Altro calcolatore | Differenza | Spiegazione |
|---|---|---|---|---|
| Contributi INPS | 2.757,00 € | 2.757 € | 0 € | — |
| Imponibile fiscale | 27.243,00 € | 27.243 € | 0 € | — |
| IRPEF lorda | 6.265,89 € | 6.266 € | ~0 € | arrotondamento |
| Detrazione lavoro dipendente | 2.044,29 € | 1.979 € | **+65,29 €** | il prototipo applica la maggiorazione +65€ (art. 13 c.1.1 TUIR, RC tra 25k e 35k); l'altro calcolatore non la applica |
| IRPEF netta | 3.221,60 € | 3.287 € | **−65,40 €** | conseguenza della riga precedente |
| Netto annuo (senza addizionali) | 24.021,40 € | 23.956 € | **+65,40 €** | stessa causa |

La differenza è interamente spiegata da una scelta normativa dichiarata (l'inclusione della maggiorazione +65€), non da un errore. Lo stesso confronto, esteso a un caso Lazio (RAL 35.000€), ha invece **rivelato un vero errore** nell'implementazione iniziale dell'addizionale regionale Lazio (flat applicato oltre soglia invece che marginale), poi corretto e documentato in §9a-quater — a dimostrazione che il confronto esterno ha avuto valore diagnostico reale, non solo di conferma.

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
