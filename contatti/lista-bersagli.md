# Lista bersagli — a chi si scrive

**Versione 22 dicembre 2026** (riscritta il 20 ottobre, aggiornata il 3, il 10, il 17 e il 24 novembre, il 15 e il 22 dicembre: REKORDATA esclusa (F24), nuovo criterio «checklist NIS2 in gara» (F25). Questa lista è stata **riscritta** dopo la verifica sul Portale Cloud ACN (F17 in `fonti.md`). La versione del 13 ottobre conteneva quattro bersagli; due di essi (**EL.CO.** e **MYS**) sono risultati già qualificati QC2 con ISO 27001 — quindi **fuori bersaglio**, vedi sotto. La lista che segue è l'esito onesto di quella verifica, non l'elenco precedente.

## Il criterio di conferma (aggiornato)

Un fornitore ICT è un bersaglio per il Check-up NIS2 **solo se tutte** queste sono vere:

1. **Serve un soggetto NIS riconoscibile** — un cliente il cui settore è nell'Allegato I o III del D.Lgs. 138/2024 (sanità, energia, trasporti, acqua, infrastrutture digitali, PA…), oppure un soggetto che ha ricevuto la comunicazione di inserimento nell'elenco ACN.
2. **Non ha già una qualificazione ACN né ISO 27001 recente.** Se il fornitore è sul Portale Cloud ACN, o espone ISO 27001/22301, il check-up diagnostico gli è inutile: sa già cosa gli manca. Va escluso.
3. **È di dimensione piccola o media.** Una grande impresa ha un ufficio compliance interno; una PMI no, ed è quella che compra una diagnosi a prezzo fisso.
4. **La leva è il cliente NIS, non il fornitore stesso.** L'email funziona se può dire: «il tuo cliente [X] ti sta elencando all'ACN con questi codici».

Il punto 2 è **nuovo** e ha eliminato due dei quattro bersagli precedenti. Va applicato a ogni candidato prima di scrivere: **una ricerca sul Portale Cloud ACN (`acn.gov.it/portale/catalogo-delle-infrastrutture-digitali-e-dei-servizi-cloud`) e una sul sito del fornitore per "ISO 27001"**. Dieci minuti che evitano l'email che brucia un contatto.

## Esclusi dalla verifica del 20 ottobre (documentati, non cancellati)

**EL.CO. (Padova) — ESCLUSO.** Piattaforma *Fenix* dichiarata «ACN — servizi SaaS qualificati di Livello 2 (QC2)» sul sito aziendale (<https://www.elco.it/>). Dispositivo Medico CE classe IIA. Ha già l'apparato; non comprerebbe una diagnosi. *Fatto che resta vero e utilizzabile:* serve 350+ strutture sanitarie, che sono soggetti NIS del settore sanitario — quindi **EL.CO. è un fornitore rilevante**, ma è il *cliente* del check-up, non il *destinatario dell'email*. Escluso dall'invio, non dalla mappa.

**MYS / WebQuality (Rovigo) — ESCLUSO.** Qualificazione **QC2** sul Portale Cloud ACN, scheda **SA-3784**, valida 30/07/2025–30/07/2028, con ISO 9001, **ISO 22301**, **ISO/IEC 20000**, CSA STAR L2, **ISO 27001** (<https://www.acn.gov.it/portale/w/sa-3784>). Stesso ragionamento: ha già la griglia che gli mostreremmo. Escluso dall'invio.

## Bersagli che restano dopo il criterio aggiornato

**MiPS Informatica S.p.A. (Genova + Firenze) — BERSAGLIO, con cautela.** Il punto forte: i suoi clienti documentati *sono* soggetti NIS e sono **nominati sulla sua stessa case history** (<https://mips-informatica.com/case-history>): **Gruppo Ansaldo Energia** (settore energia — Allegato I, settore altamente critico; gruppo >40 società, quindi *soggetto essenziale*), **Università di Genova** (PA/istruzione, Allegato III), **un primario istituto bancario nazionale** (settore bancario), e un *«ente pubblico che si affida a MiPS per la sicurezza informatica»*. Serve anche un broker marittimo (trasporti). Ha un servizio dedicato di «Consulenza GDPR» e «Sicurezza informatica»: è un MSP/fornitore rilevante per almeno **tre soggetti NIS con nome e cognome**.

  **Cautela — due problemi reali.** Primo: MiPS **organizza già eventi su NIS2** («Resilienza digitale senza confini», con un panel su *«Direttiva NIS2 e gestione delle vulnerabilità»*, <https://linkedin.com/company/mips-informatica-spa>). Non è un cliente ingenuo: è un **semi-concorrente** che sta presidiando lo stesso tema. Secondo: non risulta sul Portale Cloud ACN per un servizio di *managed services* (verificare prima dell'invio) — quindi il criterio 2 potrebbe comunque reggere, ma la leva dell'email va cambiata rispetto alla Versione B generica. A MiPS **non** si scrive «sai cosa fare al primo rinnovo»: lo sa. Gli si scrive da pari, con un fatto che gli serve operativamente.

**3MSOLUTIONS srl (Meda/Milano) — BERSAGLIO DEBOLE.** La case history (<https://www.3msolutions.it/case-history/>) nomina: **Else Solutions** (*«sfide del settore sanitario»* — il cliente più NIS-adiacente), *Liceo G. Parini* (istruzione), *Federazione Pugilistica Italiana*, e poi una serie di clienti **non NIS**: Oleodinamica Seguini, Lombarda Motori (auto), Limonta (tessile), Farmacia alla Porada, FiberTech, Akron (biotech). Cioè: **la maggior parte dei suoi clienti documentati non sono soggetti NIS.** L'unico aggancio solido è Else Solutions, che però 3M descrive genericamente come «sanitario» senza dimostrare che sia soggetto NIS. Serve una verifica su Else Solutions prima di scrivere. **Non è pronto per l'invio.**

## Versione 3 novembre 2026 — il criterio 3 era sbagliato, e ora lo so

**Cosa è cambiato.** Fino a ieri la lista si basava su case history e siti aziendali: indizi. Da oggi ho due **provvedimenti di affidamento pubblici** (F19) che nominano, con ragione sociale, P.IVA e CIG, **19 imprese** che hanno già un contratto in essere con **due** soggetti NIS sanitari (ASL Biella e ASL V.C.O.). Non sono più candidati scelti da me: sono fornitori *già scelti dal cliente NIS*.

**Il criterio 3 va riscritto.** Diceva: «È PMI. Tra 50 e 250 dipendenti». I dati di registro (F19.c) lo falsificano: i fornitori di software sanitario sono **micro-imprese** — SYSTEM TECHNOLOGY S.R.L. ha **2 dipendenti** e € 707.720 di fatturato, e manutiene l'applicativo MMG/PLS di una ASL. SHORR KAN: 11–50. METROPOLIS: 10–15. Il mercato reale è questo. Il criterio corretto è:

> **Il fornitore ha un contratto con un soggetto NIS (provato dall'atto) e non ha una funzione compliance interna (provata dai dipendenti).** Sotto i ~20 dipendenti la struttura non esiste; sopra i 250 c'è un ufficio interno, non serve una diagnosi a prezzo fisso.

Il resto del criterio (punti 1, 2, 4) regge: soggetto NIS riconoscibile, assenza di ISO 27001/qualifica ACN, leva del cliente NIS.

## Versione 10 novembre 2026 — Giada Progetti esce, ME.S.I.S. entra come primo contatto

**Cosa è cambiato.** La candidata indicata il 3 novembre come primo bersaglio (**GIADA PROGETTI**, la sola con *tre* committenti pubblici) è **esclusa**: il suo sito elenca **UNI EN ISO 27001** tra le certificazioni scaricabili (<https://www.giadaprogetti.it/it/certificazioni>, letto il 10 novembre 2026). Ha già il SGSI con cui il Check-up aprirebbe. Il fatto è documentato in `fonti.md` F19.f.

**Chi prende il suo posto.** **ME.S.I.S. S.r.l.** (P.IVA 01252940430, Macerata): **7 dipendenti**, € 997.115 di fatturato 2024, cliente ASL Biella per il software trasfusionale *Pellicano TMM*; il sito `mesis.it` **non** menziona ISO 27001 e l'email di contatto è diretta (`mesis@mesis.it`). È il profilo esatto del criterio: micro-impresa tecnica, contratto critico con un soggetto NIS, nessuna funzione di compliance.

**Correzione di fonti.** L'URL delle determine di ASL Biella è stato rettificato in `fonti.md` F19.a: `trasparenza.aslbi.piemonte.it/media/8520/download` è la **Det. 680**, non la **642**. I dati (16 fornitori, P.IVA, corrispettivi) sono confermati rileggendo la Det. 642 sul PDF corretto (16 pagine).

## Bersagli verificati — dalla fonte, non dall'ipotesi

Tutti sotto hanno **contratto in essere con un soggetto NIS sanitario**, documentato da una determinazione pubblica. La colonna "esito" è la verifica preliminare (dimensione da banche dati di registro; da completare con la ricerca sul sito per ISO 27001 prima dell'invio).

| # | Impresa | P.IVA | Sede | Dimensione (fonte) | Cliente NIS documentato | Esito preliminare |
|---|---|---|---|---|---|---|
| 1 | **AXIOS INFORMATICA S.R.L.** | 03166670244 | **Vicenza** | micro | ASL Biella (mensa/Prandium) | **ESCLUSO** — espone **ISO 27001** (cert. 55819) + **ISO 22301** + **qualifica ACN QC1/QC2** (verificato 17/11/2026) |
| 2 | **GIADA PROGETTI S.R.L.** | 02248420263 | Pieve di Soligo (TV) | 4 dipendenti; € 1,40 M (2025) | ASL Biella; ASL5 Spezzino (Det. 1039/2026); ATS Brianza | **ESCLUSO** — espone **UNI EN ISO 27001** (+20000, 9001, 27017/27018) sul sito (verificato 10/11/2026) |
| 3 | **LIZARD S.R.L.** | 01867040220 | Trento | 20+ anni, € 4,2 M (2025) | ASL Biella (teledidattica) | **ESCLUSO** — vende cyber security/cloud/managed service: **concorrente** (lizardnet.it, verificato 17/11/2026) |
| 4 | **ME.S.I.S. S.R.L.** | 01252940430 | Macerata (MC) | **7 dipendenti**; € 997.115 (2024) | ASL Biella (TMM/Trasfusionale) | **candidato forte** — micro-impresa, sito mesis.it senza menzione ISO 27001; email diretta `mesis@mesis.it` |
| 5 | **METROPOLIS S.R.L.** | 10368880158 | Assago (MI) | **12 dipendenti** (2025); € 2,76 M | ASL Biella (Punti Gialli); ASL Napoli 1, ASL Alessandria, Osp. San Raffaele, Cardarelli, Regione Lombardia, Comune di Roma/Bologna, IOV | **BERSAGLIO 3 — CONFERMATO (8/12)** — puntogiallo.it **e** registro Kompass espongono solo **ISO 9001:2015** (+UNI/PdR 125): nessuna ISO 27001, verificato su due fonti indipendenti. **Email dedicata pronta** (`metropolis-email-pronta.md`). Resta controllo positivo su registro Accredia e conferma P.IVA senza omonimia. Vedi F23 |
| 6 | **REKORDATA S.R.L.** | 05185750014 | Napoli | **85 dipendenti**; € 72,7 M (2025) | ASL Biella (FileMaker) | **ESCLUSO** — certificata **ISO/IEC 27001:2022** (+9001, +14001) dichiarata sul proprio sito `espresso.it` e confermata su akta.pro; **85 dipendenti**, 10 filiali, controllata R-Store S.p.A.; linea *Cybersecurity Solutions*/compliance = **semi-concorrente** (verificato 15/12/2026). Vedi F24 |
| 7 | **SHORR KAN S.R.L.** | 07831320010 | Torino | **11–50 dipendenti** (22 su LinkedIn) | ASL Biella (Canopo, medicina del lavoro) | **ESCLUSO** — espone ISO 27001:2022 + 27017 + 27018 + 9001 (verificato 03/11/2026) |
| 8 | **SYSTEM TECHNOLOGY S.R.L.** | 02387320985 | Botticino (BS) | 2 dipendenti | ASL Biella (MMG/PLS) | **DATO INATTENDIBILE** — la P.IVA corrisponde a una ditta CAD/CAM omonima, non al fornitore MMG/PLS: da risolvere sull'atto |
| 9 | **BIM ITALIA / GPI S.P.A.** | 01944260221 | Trento | grande gruppo | ASL Biella, ASL V.C.O. | **ESCLUSO** — il check-up non è per un gruppo da migliaia di dipendenti |
| 10 | **DEDALUS ITALIA S.P.A.** | 05994810488 | Firenze/Milano | gruppo | ASL Biella, ASL V.C.O. | **ESCLUSO** — grande fornitore sanitario strutturato |
| 11 | **METEDA S.R.L.** (impresa IQVIA) | 01713290441 | Roma / S.B. del Tronto | >50; gruppo IQVIA | ASL Biella (MetaClinic) | **ESCLUSO** — espone **ISO/IEC 27001:2022** + 27017/27018 (meteda.it/qualita) e appartiene al gruppo IQVIA (17/11/2026) |
| 12 | **TINEXTA INFOCERT S.P.A.** | 07945211006 | Roma | grande | ASL Biella (firma remota) | **ESCLUSO** — gruppo quotato |
| 13 | **ZUCCHETTI AXESS S.P.A.** | 03537610960 | Brescia | grande | ASL Biella (timbratrici) | **ESCLUSO** — gruppo Zucchetti |
| 14 | **CITTÀ STUDI S.P.A.** | 01491490023 | Biella | società partecipata pubblica | ASL Biella, ATS | **ESCLUSO** — partecipata regionale, non è una PMI privata |
| 15 | **SINED S.R.L.** | 01757941206 | Bologna | **11–50 dipendenti**; gruppo THÉRADIAL | ASL Biella (Medware dialisi, € 70.000) + Det. 680 (€ 10.000) | **BERSAGLIO 2 — CONFERMATO 4/4** — solo ISO 9001 + 13485, nessuna 27001, nessuna ACN (verificato 17/11/2026). Email pronta |
| 16 | **ALFAHEALTH S.P.A.** | — | Roma | n.d. | ASL V.C.O. | da verificare |
| 17 | **FUJIFILM HEALTHCARE ITALIA S.p.A.** | 11025740157 | Segrate (MI) | >200 dip.; € 113 M | ASL Biella (RIS/PACS) | **ESCLUSO** — **ISO 27001:2022** cert. n. 40672 + 27017/27018; fuori anche per dimensione (17/11/2026) |
| 18 | **ME.TE.DA. S.R.L.** | — (F19.e la cita come 01713290441, che è di METEDA: da rileggere sull'atto) | n.d. | n.d. | ASL Biella (MetaClinic) | **PENDENTE** — P.IVA da correggere sull'atto; non verificabile per ora |

**Ordine di lavorazione (rivisto 8 dicembre 2026):** **tre email pronte all'invio**, nessuna inviata. #4 **ME.S.I.S.** (7 dipendenti, un contratto ASL Biella, nessuna ISO 27001 → **primo invio**, email pronta), #15 **SINED S.R.L.** (**due** contratti ASL Biella, 11–50 dipendenti, solo ISO 9001+13485 → **secondo invio** 2-3 giorni dopo, email pronta), #5 **METROPOLIS** (12 dipendenti, parco clienti sanitario/PA + totem su PagoPA/ANPR, solo ISO 9001 → **terzo invio**, email pronta da F23). Il foglio operativo è **`AZIONE-15-MINUTI.md`**: quattro passi, 15 minuti, tre email.

**Cambio di metodo del 24 novembre 2026.** Il 17 novembre il collo di bottiglia era «trovare altri PMI senza SGSI». Oggi `fonti.md` F21 mostra una strada più diretta: **partire dall'allegato NIS2 del committente, non dal fornitore**. Chi pubblica l'allegato (ASL V.C.O., GARR, e chi altro lo fa) ha già deciso che i suoi fornitori compilano una Checklist entro un mese dalla stipula; i fornitori sono **nominati nell'atto di aggiudicazione**, quindi la lista si legge invece di indovinarla. Il nuovo prodotto «Risposta alla Checklist» (`prodotto/checklist-cliente-risposta.md`) è pensato per questo canale. Vedi ADR 0007.

**Usciti nella verifica del 17 novembre** (F20, `fonti.md`): #1 AXIOS (ISO 27001 + 22301 + ACN QC1/QC2), #3 LIZARD (concorrente: vende cyber security), #11 METEDA (ISO 27001 + gruppo IQVIA), più #17 FUJIFILM (ISO 27001). **#2 GIADA PROGETTI** era già uscita il 10 novembre.

**Scartati nella verifica del 3 novembre:** #7 SHORR KAN (ISO 27001 esposta) e #8 SYSTEM TECHNOLOGY (omonimia: P.IVA non attribuibile). **Aggiornamento del 10 novembre:** si aggiunge **#2 GIADA PROGETTI**, esclusa perché il suo sito espone **UNI EN ISO 27001**. Lezione: il numero di contratti NIS non è la variabile — lo è **avere o non avere un SGSI certificato**. Come da metodo: verificare costa un nome, non verificare costa l'invio.

**Cosa manca prima dell'invio.** Per i candidati "da completare" servono, per ciascuno: sito aziendale (sede, persone, email diretta non `info@`), ricerca `ISO 27001` sul sito, ricerca sul Portale Cloud ACN. Sono 10 minuti a testa, ripetibili con la scheda `contatti/tools/verifica-bersaglio.md`. **Un nome senza quei tre controlli non entra in lista.**

## Restano in mappa (non destinatari)

**MiPS Informatica S.p.A.** e **3MSOLUTIONS srl**: invariati rispetto alla versione del 20 ottobre — MiPS è **semi-concorrente** (organizza eventi NIS2, ha case history con clienti NIS nominati) e 3MS resta **debole** (cliente sanitario non dimostrato). Nessuno dei due è pronto per l'invio.

**EL.CO. (Padova)** e **MYS / WebQuality (Rovigo)**: esclusi (QC2 + ISO 27001). Documentati, non cancellati.

## Cosa fare, concretamente, al prossimo giro

La lista è passata da **quattro nomi con leva già scritta** a **un nome solido (MiPS, da rifinire) più uno debole (3MSOLUTIONS, da verificare)**. Non è un passo indietro: è la conseguenza di aver verificato. L'alternativa era spedire a EL.CO. e MYS un'email che li avrebbe fatti sorridere.

Il criterio 2 è anche il modo per **trovarne di nuovi in fretta**: sul Portale Cloud ACN, i *non* presenti sono la lista dei candidati. La mossa del prossimo giro è prendere 10 MSP che servono ospedali/utility nel Nord Italia e passare ciascuno per il filtro dei quattro punti.

## Vincoli che non cambiano

- L'invio richiede il **titolare umano** e il suo account. Nessuna email parte da qui.
- **Nessun cliente esistente va dichiarato** in questi materiali.
- Prima di ogni invio: sostituire tutti i segnaposto e rileggere i fatti di `fonti.md` che l'email cita.

---

## Addendum 1° dicembre 2026 — il canale «Referente CSIRT entro il 31/12/2026» (F22)

**Cosa cambia.** F22 introduce una scadenza **fissa e vicinissima** che non esisteva nei materiali precedenti: per i soggetti inseriti nell'elenco NIS **nel 2026**, la designazione del **Referente CSIRT** va fatta **entro il 31/12/2026**, e dal **1° gennaio 2027** decorre l'obbligo di notifica incidenti (Det. ACN 127437/2026, art. 7; FAQ ACN GEN.7). Sono ~30 giorni. A differenza del termine delle misure (F2, di coorte e quindi rimandabile), **questa è una data di calendario**.

**Nuovo criterio di selezione (si aggiunge ai quattro, non li sostituisce).** Un candidato è **più forte** se il suo cliente NIS ha **comunicazione di inserimento nel 2026**: quel cliente è in finestra di adempimento *adesso*, e il suo fornitore ICT è la persona a cui chiederà di essere designato Referente CSIRT o di predisporre la procedura di notifica a 24 ore. Il segnale da cercare nella ricerca: contratti/forniture firmati nel 2026 a committenti che hanno annunciato l'inserimento in elenco nel 2026.

**Email dedicata:** `contatti/email-invio/referente-csirt-email-pronta.md`.

**Avvertenza di rigore (da non perdere).** L'obbligo di nominare il Referente CSIRT è **del soggetto NIS**, non del fornitore. L'email non afferma il contrario: dice che *il cliente* del destinatario ha quella scadenza. Chi scrive «anche tu devi nominare un referente» sbaglia la norma e brucia il contatto. Il fornitore è toccato in due modi verificabili: (i) è il candidato naturale a *essere* il referente, (ii) riceve clausole di supply chain (F18/F21) che chiedono capacità di notifica in 24 ore.

**Nota di cautela identica a MiPS.** Un MSP che organizza già eventi NIS2 conosce la scadenza. A lui non si scrive la data: gli si scrive un fatto operativo che gli serve per i suoi clienti (come si sostiene la designazione e la procedura a 24 ore, con un referto difendibile).

---

## Addendum 8 dicembre 2026 — METROPOLIS si chiude, e la lista ha **tre destinatari pronti**

**Cosa cambia.** F21.d lasciava METROPOLIS in sospeso con una cautela dichiarata (potrebbe avere un SGSI non esposto). La verifica di oggi (F23) la scioglie nel verso utile: **il sito aziendale `puntogiallo.it` E il registro Kompass espongono entrambi solo ISO 9001:2015** — nessuna ISO 27001 su nessuna delle due fonti indipendenti. Il parco clienti pubblicato è quasi interamente **sanitario e PA** (ASL Napoli 1, ASL Alessandria, San Raffaele, Cardarelli, Regione Lombardia, Comune di Roma/Bologna, IOV). I quattro criteri reggono. **METROPOLIS passa da "possibile" a "confermato".**

**Perché cambia il valore di questa lista.** Prima di oggi: due email pronte (ME.S.I.S., SINED) e un terzo bersaglio condizionato. Adesso: **tre email pronte e tre destinatari confermati**, ciascuno con un angolo diverso (contratto singolo / contratti multipli / merito tecnico). E soprattutto: **una scadenza a 3 settimane** (Referente CSIRT entro 31/12/2026, F22) che riguarda il *cliente* di ciascuno dei tre.

**La lettura onesta.** Il valore marginale di scrivere un quarto materiale è ormai **quasi zero**: il collo di bottiglia non è più l'informazione, è l'invio. Tutto ciò che poteva essere preparato senza il titolare è preparato. Il file `AZIONE-15-MINUTI.md` esiste proprio per questo: rende il passo residuo meccanico (sostituire quattro segnaposto, inviare tre email, registrare gli esiti). **Un quarto bersaglio aggiungerebbe un'ora di lavoro e nessun euro.**

## Criterio di ricerca nuovo — 22 dicembre 2026: la checklist NIS2 in gara è un contatto caldo (F25)

Finora i destinatari si trovavano per **induzione**: da un contratto in essere si risale al fornitore. F25 apre una pista **diretta** e con meno concorrenza: **cercare le gare che hanno allegata la Checklist di Conformità ICT & Cybersecurity NIS2**, perché chi riceve quella lettera di invito ha *già* un documento da compilare con scadenza e valore di autodichiarazione.

**Il segnale, verificabile in dieci minuti.** Una procedura di gara pubblica in cui, tra gli allegati, compare una delle stringhe: *«Checklist di Conformità»*, *«Clausole di gestione della compliance NIS2»*, *«Allegato … NIS2»*. Il caso concreto (ASL V.C.O., Det. 1042/2026 — F25) mostra che è già prassi di un soggetto NIS sanitario. Chi ha ricevuto l'invito ha la checklist in mano e un termine; chi non l'ha ancora visto la scopre quando perde l'appalto.

**Perché è meglio dell'induzione.** (i) Il destinatario non va convinto che la NIS2 lo riguarda: la checklist è *nel suo fascicolo di gara*. (ii) La leva è in euro, non in astratto: un appalto da 1,5–1,7 M€ che si gioca (anche) sulla capacità di compilare la checklist. (iii) Il segmento è quello giusto — i fornitori che entrano in gare sanitarie/PA sono le stesse micro-imprese dei bersagli già verificati (ME.S.I.S. è ASL Biella: lo stesso tipo di fornitore).

**Come si applica.** Cercare le gare del 2026 con allegato NIS2 (portali: Sintel/Aria, aslvco.it, portali acquisti di ASL e Aziende Ospedaliere) → risalire ai **fornitori invitati** (spesso nominati nella determina di aggiudicazione, con ragione sociale e P.IVA) → passare ciascuno per i quattro punti del criterio (senza ISO 27001, micro-impresa, cliente NIS provato dall'atto). Il primo invio non è più «a freddo»: cita l'allegato che il fornitore ha ricevuto.

---
