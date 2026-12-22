# nis2-service

Materiale commerciale per **due servizi** a prezzo fisso sul D.Lgs. 138/2024:

1. **Check-up NIS2** (1.490 EUR) — una diagnosi: dice se l'organizzazione è soggetto NIS e come, quali misure di base le mancano, e in che ordine intervenire. Prodotto di ingresso per chi non ha ancora una richiesta in mano.
2. **Risposta alla Checklist di conformità NIS2** (1.900 EUR) — un documento depositabile: compila e sostiene la Checklist che un committente soggetto NIS ha allegato al contratto, **con scadenza** (nel caso documentato, entro un mese dalla stipula) e valore di dichiarazione sostitutiva. Vende urgenza, non diagnosi. Vedi `prodotto/checklist-cliente-risposta.md` e ADR 0007.

Il secondo è la novità del **24 novembre 2026**: nasce da due fonti primarie (ASL V.C.O. e Consortium GARR) che mostrano come la clausola NIS2 sia già diventata, dal lato committente, un **modulo da firmare con una data**. Vedi `fonti.md` F21.

## Documenti

| File | Cos'è |
|---|---|
| `AZIONE-15-MINUTI.md` | **⭐ Il foglio operativo per il titolare.** Quattro passi, 15 minuti, tre email pronte da inviare (ME.S.I.S., SINED, METROPOLIS). È l'unico file che serve leggere per far partire il primo contatto. |
| `offerta-checkup.md` | **Scheda servizio, una pagina.** Cosa consegniamo, tempi, cosa non è compreso, prezzo. |
| `email-primo-contatto.md` | **Due bozze di email a freddo** (una per soggetto NIS, una per fornitore di soggetto NIS) + note d'uso. *Da inviare solo dal titolare umano.* |
| `traccia-checkup.md` | **Scaletta della call** di inquadramento: 50 domande in 3 blocchi, e l'ordine delle priorità nel referto. |
| `fonti.md` | **Fatti normativi verificati** su fonti primarie, con URL e data di verifica. È il documento portante: tutto il resto cita questo. |
| `perdita-di-trattativa.md` | **Perché il materiale pronto non basta.** La domanda che blocca la firma, le trappole in ordine di frequenza, e l'ordine dei destinatari (il fornitore viene prima). |
| `dopo-il-checkup.md` | **La risposta alla domanda che blocca la firma:** cosa costa l'adeguamento, e cosa potete fare a costo zero. Da consegnare dopo il referto, non al posto del referto. |
| `mercato-prezzi.md` | Riferimenti di prezzo di mercato e lettura della saturazione del mercato. |
| `prodotto/checklist-cliente-risposta.md` | **Secondo prodotto: risposta alla Checklist di conformità del committente.** Cos'è, cosa consegna, prezzo (1.900 EUR), e come si trova il destinatario. Nasce da F21. |
| `contatti/email-invio/checklist-allegato-d-email-pronta.md` | **Email pronta** per il nuovo prodotto (fornitore con una Checklist NIS2 da compilare). *Da inviare solo dal titolare umano.* |
| `contatti/email-invio/referente-csirt-email-pronta.md` | **Email pronta** sul canale «Referente CSIRT entro il 31/12/2026» (F22): per un fornitore ICT/MSP che serve clienti soggetti NIS inseriti nel 2026. *Da inviare solo dal titolare umano.* |
| `contatti/email-invio/metropolis-email-pronta.md` | **Email pronta — terzo bersaglio** (F23): Metropolis S.r.l. / Punto Giallo®, fornitore di totem self-service a un parco clienti sanitario/PA (ASL Napoli 1, ASL Alessandria, San Raffaele…). Angolo tecnico: i totem gestiscono PagoPA/ANPR. *Da inviare solo dal titolare umano.* |
| `fonti/asl-vco-checklist-conformita-ict-cybersecurity.pdf` | **Fonte primaria nuova (F25):** la *Checklist di Conformità ICT & Cybersecurity* allegata come **Allegato D** alla gara ASL V.C.O. (Det. 1042/2026) — 47 campi, 12 ancorati agli artt. 21/23 NIS2, valore di dichiarazione sostitutiva. È la prova che la checklist è un documento di gara con data e valore in euro. |
| `contatti/lista-bersagli.md` | **La lista dei destinatari, ristretta e verificata.** Criterio di conferma a quattro punti (serve un cliente NIS; **non** già qualificato ACN/ISO 27001; PMI; leva = cliente NIS). Documenta anche i bersagli scartati dopo la verifica. |
| `contatti/tools/verifica-bersaglio.md` | **La scheda di verifica compilabile** per ogni candidato, con le schede reali di MiPS, 3MSOLUTIONS, EL.CO. e MYS. Rende il criterio ripetibile e la decisione ricostruibile. |
| `contatti/README.md` | Il metodo per costruire le righe successive della lista. **Addendum del 27 ottobre**: il segnale qualificante è cambiato — si parte dagli allegati contrattuali NIS2 pubblicati dalle stazioni appaltanti (vedi F18). |
| `CONTEXT.md` | Glossario del dominio. |
| `AGENTS.md` | Istruzioni per agenti: regole, errori da non rifare, vincoli commerciali. |
| `docs/adr/` | Decisioni di prodotto (perché solo diagnosi; perché questo prezzo). |

## Il punto centrale

Le due affermazioni più ripetute sul mercato NIS2 italiano sono **imprecise**, e la differenza è verificabile:

1. **"La scadenza è il 31 ottobre 2026."** Il termine è 18 mesi dalla ricezione della comunicazione individuale di inserimento: per la coorte 2025 cade intorno a ottobre 2026, per chi è stato inserito nel 2026 è il **31 luglio 2027**. (ACN, FAQ MSB.3)
2. **"Sanzioni fino a 10 milioni o il 2%."** Vale per i **soggetti essenziali**. Per i **soggetti importanti** — dove ricade gran parte delle imprese medie — il massimo è **7 milioni o l'1,4%**. (art. 38 c. 9, D.Lgs. 138/2024)

Chi vende NIS2 citando le cifre sbagliate è riconoscibile da chi compra. Questo repo esiste anche per non essere quel fornitore.

3. **"I fornitori restano fuori dalla NIS2."** Dal 2026 i soggetti NIS — oltre **21.000**, di cui almeno 5.000 essenziali — devono comunicare all'ACN l'elenco dei propri **fornitori rilevanti** (Determinazione ACN 127437/2026, art. 18), con finestra **15 aprile – 31 maggio**. Da quell'elenco l'ACN individua ulteriori soggetti obbligati, anche piccole e micro-imprese (art. 3, c. 13). Il fornitore però **non diventa soggetto NIS automaticamente**: la formulazione corretta è che l'esposizione diventa concreta e documentata. Chi scrive la versione forte sta vendendo paura, non la norma.

## Da dove parte la vendita

Il materiale è pronto; ciò che mancava era la risposta alla domanda *"e dopo il check-up quanto mi costa tutto?"*, senza la quale la diagnosi non si vende. È in `perdita-di-trattativa.md` (il meccanismo) e `dopo-il-checkup.md` (la risposta operativa).

L'ordine dei destinatari è invertito rispetto alla prima stesura: **il fornitore di soggetto NIS viene contattato prima del soggetto NIS**. Il soggetto obbligato ha già la scadenza addosso e ha già cercato qualcuno; il fornitore scopre il rischio quando il cliente glielo comunica, ed è costretto **dal cliente** — quindi ha fretta oggi.

## Vincoli

- **Nessun contatto viene fatto da qui.** Firma, invio e incasso richiedono il titolare umano.
- **Nessun cliente viene dichiarato.** Niente case study o loghi non autorizzati per iscritto.
- **Nessun fatto normativo viene inventato.** Ogni affermazione consegnabile cita un atto e una fonte primaria in `fonti.md`.

## Stato

Materiale pronto per la vendita. Aggiornato il **27 ottobre 2026**.

**Chiuso il 20 ottobre — due cose, entrambe dal testo primario.** (1) Le cifre «**37 misure, 87 requisiti**» dell'Allegato 1 non sono più su fonte secondaria: sono contate direttamente sul documento ACN ufficiale (`fonti.md` **F16**), quindi citabili con sicurezza nel referto. (2) La lista bersagli è stata **verificata contro il Portale Cloud ACN** e **ristretta**: EL.CO. e MYS, che erano i due candidati migliori, sono risultati **già qualificati QC2 con ISO 27001** (`fonti.md` **F17**) — non comprerebbero una diagnosi, perché l'hanno già subita in sede di qualifica. La lista passa così a **un bersaglio solido (MiPS Informatica) e uno debole (3MSOLUTIONS)**, con un criterio di conferma a quattro punti che esclude i già-qualificati (ADR 0005).

Non è un passo indietro: è il passo che evita di spedire a un fornitore QC2 un'email che afferma il falso.

**Aggiornato il 27 ottobre — un fatto primario nuovo, e una lista che si svuota.** Due cose, entrambe conseguenza di aver verificato invece di supporre.

**(1) Il fatto nuovo (F18).** Ho trovato, scaricato e letto il documento che mancava all'argomento di vendita: un **allegato contrattuale NIS2 reale, pubblico**, pubblicato da una Azienda Sanitaria Locale (A.S.L. V.C.O.) e destinato ai propri fornitori. Non un comunicato o una guida: l'allegato al contratto, con **13 obblighi numerati e sette termini espressi in giorni/ore** — notifica incidenti a 24 ore, patch critiche a 7 giorni lavorativi, piano di remediation a 10 giorni, log conservati 12 mesi, SBOM, audit annuali obbligatori. È la differenza tra «la norma chiede la sicurezza della catena di fornitura» (astratto) ed **«ecco il modulo che il tuo cliente ti farà firmare»** (verificabile). Il Check-up smette di essere un'idea e diventa la risposta documentata a una checklist che esiste già.

**(2) La lista si svuota, e va detto.** Riaprendo le schede, **MiPS Informatica è passata da "OK con cautela" a NO**: ha **33 dipendenti** (sotto la soglia dei 50, quindi al più è un fornitore, non un soggetto obbligato) e — fatto decisivo — **vende essa stessa "Legal & Compliance Service: GDPR, NIS2, ISO 27001"** più un SOC/NOC H24. È un **concorrente attrezzato**, non un cliente. La sua case history, citata come fonte il 20 ottobre, oggi **non è più raggiungibile**. L'altro candidato, 3MSOLUTIONS, era già stato scartato. **Conseguenza onesta: oggi la lista dei destinatari è vuota.**

Non è un fallimento del materiale: è il risultato di aver verificato due candidati che sembravano buoni. Il metodo in `contatti/README.md` ha però ora un punto di partenza migliore (F18): **partire dagli allegati contrattuali NIS2 pubblicati dalle stazioni appaltanti e risalire ai loro fornitori ICT**, invece di sperare di indovinare dieci MSP giusti.

Manca, e richiede il titolare umano: dati di fatturazione nella scheda servizio (P.IVA, email, telefono), e l'invio delle email — che, dato lo stato della lista, oggi non ha ancora un destinatario verificato.

**Aggiornato il 10 novembre — un bersaglio verificato, un errore di fonte corretto, l'email pronta.**

Oggi il lavoro è stato di *verifica*, e ha prodotto due risultati opposti e una rettifica.

**(1) Il primo bersaglio verificato esiste: ME.S.I.S. S.r.l.** (P.IVA 01252940430, Macerata). Sette dipendenti, € 997.115 di ricavi 2024, cliente **ASL Biella** per il software trasfusionale *Pellicano TMM* (€ 16.320/anno, letto sull'atto). Espone **solo ISO 9001**, non ISO 27001 (<https://www.mesis.it/>, letto il 10/11/2026). Supera tutti e quattro i criteri: cliente NIS provato, nessuna ISO 27001, micro-impresa, leva contrattuale. L'email è **compilata e pronta** in `contatti/email-invio/mesis-email-pronta.md` — manca solo la firma del titolare.

**(2) Il candidato che sembrava migliore è uscito.** **GIADA PROGETTI** (la sola con *tre* committenti pubblici) espone **UNI EN ISO 27001** tra le certificazioni del proprio sito: ha già il SGSI con cui il Check-up aprirebbe. Esclusa. La lezione — il numero di contratti NIS non è la variabile discriminante: lo è **avere o non avere un SGSI certificato** — è ora la regola del criterio 2.

**(3) Rettifica di fonte.** L'URL `trasparenza.aslbi.piemonte.it/media/8520/download`, citato il 3 novembre come *Det. ASL Biella 642*, è in realtà la **Det. 680 del 26/06/2026** (PNRR telemedicina, € 118.623,04, quattro fornitori). I dati della Det. 642 (16 fornitori, P.IVA, importi) sono stati riletti sul PDF corretto (16 pagine) e confermati; ora le due determine sono separate in `fonti.md` (F19.a / F19.e). L'errore non ha toccato i dati — solo l'attribuzione.

**Il singolo passo che sblocca il primo incasso:** il titolare apre `contatti/email-invio/mesis-email-pronta.md`, inserisce la propria firma (P.IVA, telefono, email) e invia a `mesis@mesis.it`. Tutto il resto è verificato.

**Aggiornato il 15 dicembre 2026 — l'ultimo candidato senza verifica è chiuso (escluso), la lista non ha più buchi.**

REKORDATA S.R.L. (l'ultima riga «da completare» della lista bersagli) è **esclusa**: è certificata **ISO/IEC 27001:2022**, ha **85 dipendenti** e € 72,7 M di fatturato, ed è un integratore con linea *Cybersecurity Solutions*. Tre criteri su quattro cadono. Vedi `fonti.md` **F24**. Effetto: la lista bersagli passa da *«tre destinatari pronti + un buco»* a **tre destinatari pronti e nessuna riga aperta**. La verifica del registro **Accredia** per METROPOLIS resta l'unico controllo positivo non eseguito (endpoint non interrogabile: la ricerca Accredia è JS/sessione, non estraibile via HTTP — l'assenza di risultato **non** è prova di assenza di certificato); resta dichiarata come cautela residua in F23, non nascosta.

**Aggiornato l'8 dicembre 2026 — il terzo bersaglio si conferma, e il collo di bottiglia si sposta sull'invio.**

METROPOLIS S.r.l. / Punto Giallo® (Assago) passa da bersaglio *possibile* a **confermato**: sia il sito `puntogiallo.it` sia il registro Kompass espongono solo **ISO 9001:2015**, nessuna ISO 27001, su due fonti indipendenti; il parco clienti pubblicato è quasi tutto sanitario/PA (ASL Napoli 1, ASL Alessandria, San Raffaele, Regione Lombardia, Comune di Roma/Bologna). Vedi `fonti.md` **F23**. Con METROPOLIS, la lista ha **tre email pronte e tre destinatari confermati** (ME.S.I.S., SINED, METROPOLIS), ciascuno con un angolo diverso.

Con tre email pronte, il valore di scrivere un quarto materiale è **quasi zero**: il blocco non è più l'informazione, è l'invio. Per questo è stato scritto **`AZIONE-15-MINUTI.md`** — quattro passi che rendono l'invio meccanico (sostituire 4 segnaposto, inviare 3 email, registrare gli esiti). **Un quarto bersaglio aggiungerebbe un'ora di lavoro e nessun euro.**

**Il singolo passo che sblocca il primo incasso:** il titolare apre `AZIONE-15-MINUTI.md`, esegue i quattro passi (firma → ME.S.I.S. → SINED + METROPOLIS → registra esiti). La prima email parte in 5 minuti.

**Aggiornato il 22 dicembre 2026 — la checklist NIS2 non è un'ipotesi: è un allegato di gara con un valore in euro (F25).**

Oggi il lavoro ha prodotto **una fonte primaria nuova**, non una pagina di teoria. Ripresa la pista delle clausole di F21.a, è stato trovato il **procedimento di affidamento** in cui quelle clausole diventano un documento di gara: la **Det. A.S.L. V.C.O. n. 1042 del 07/08/2026** (tre procedure negoziate, Alfahealth/Dedalus/GPI, € 1,5–1,7 M€) con, tra gli allegati, l'**Allegato D — Checklist di Conformità ICT & Cybersecurity** (archiviato in `fonti/`). Il fatto: la checklist va **compilata e sottoscritta come *prefiltro obbligatorio*** e le sue dichiarazioni «hanno **valore di dichiarazione sostitutiva di certificazione** … e **costituiscono parte integrante dell'offerta**». 47 campi, **12 ancorati agli artt. 21/23 NIS2** (MFA, cifratura, SLA di patch 72h, segmentazione, subfornitori, IRP, notifica CSIRT).

**Perché cambia il valore del prodotto, non solo il fatto.** F21 aveva provato che la checklist *esiste*; F25 prova che decide l'ammissibilità a un appalto da 1,5–1,7 M€ per 36 mesi. Il prodotto «Risposta alla Checklist» (1.900 EUR) non vende più una diagnosi: vende la compilazione corretta di un allegato di gara che è un'autodichiarazione (falso → sanzione). E apre un **criterio di ricerca nuovo** — la gara con checklist allegata è un **contatto caldo** — registrato in `contatti/lista-bersagli.md`.

**Cautela (dichiarata in F25, non nascosta).** La checklist è uno strumento del *committente* (redatta da Altea 365 S.r.l.), non un atto ACN; le clausole sono obbligo **contrattuale** del fornitore verso il committente, non un obbligo NIS2 diretto del fornitore (che resta quello di F2/F22). E le SLA di patching dei due documenti divergono (72h nella checklist, 7 gg lavorativi nelle clausole): due documenti distinti, da non presentare come un unico standard.

**Il singolo passo che sblocca il primo incasso:** invariato — il titolare apre `AZIONE-15-MINUTI.md` ed esegue i quattro passi (firma → ME.S.I.S. → SINED + METROPOLIS → registra esiti). La prima email parte in 5 minuti. F25 non cambia il collo di bottiglia (l'invio), ma alza il valore di ciò che si vende quando qualcuno risponde.
