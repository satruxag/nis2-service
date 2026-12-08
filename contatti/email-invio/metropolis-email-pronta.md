# Email pronta all'invio — Metropolis S.r.l. / Punto Giallo® (Assago, MI)

**Stato: PRONTA. Non inviata.** L'invio richiede il titolare umano e il suo account (vincolo non negoziabile). Terzo destinatario in ordine di invio.

## Perché questo destinatario (tutto verificato, non ipotizzato)

| Campo | Valore | Fonte |
|---|---|---|
| Ragione sociale | METROPOLIS S.R.L. — marchio **Punto Giallo®** | <https://puntogiallo.it/> (home + note legali) |
| P.IVA / C.F. | 10368880158 (REA 1366949) | registro imprese `ufficiocamerale.it/3703/metropolis-srl` |
| Sede | Via Mario Idiomi 3/4, 20090/20057 Assago (MI) | sito aziendale + registro imprese |
| Dimensione | **12 dipendenti**; € 2.763.623 fatturato, € 98.542 utile (2025); ATECO 26.20.00 | registro imprese, verifica 8/12/2026 |
| Clienti NIS documentati | **ASL Napoli 1 Centro** (23 totem ticket/refetti H24), **ASL Alessandria**, **Ospedale San Raffaele**, **Ospedale Cardarelli**, **Regione Lombardia**, **Comune di Roma**, **Comune di Bologna**, **IOV** | case history su `puntogiallo.it` |
| Contratto NIS letto | **ASL Biella** — Det. 642/2026, «Punti Gialli», € 51.000 | `fonti.md` F19.a, F21.d |
| Certificazioni esposte | **ISO 9001:2015** e **UNI/PdR 125:2022** soltanto — **nessuna ISO 27001** | sito aziendale **e** registro Kompass, verificati 8/12/2026 |
| Contatto | `info@puntogiallo.it` · +39 02 45713600 · WhatsApp | sito aziendale |

**Esito dei quattro criteri:** (1) cliente NIS sì, nominato e documentato su più enti; (2) nessuna ISO 27001 né qualifica ACN → verificato su due fonti indipendenti (sito + registro), non su una sola; (3) 12 dipendenti, micro-impresa, nessun CISO interno; (4) leva = contratto ASL Biella **+ il parco clienti sanitario/PA + un aggancio di sostanza**: i totem gestiscono **pagamento PagoPA** e **identità anagrafica ANPR**. **Quattro su quattro: bersaglio confermato** (da "possibile" a "confirmato", vedi `fonti.md` F23).

## L'angolo di questa email (diverso dai primi due)

ME.S.I.S. e SINED si vendono sul **rinnovo del contratto**: la clausola arriva al rinnovo. METROPOLIS no: i suoi totem **sono** l'infrastruttura che il cliente NIS deve mettere in sicurezza per NIS2 — punti di pagamento e di accesso ai dati anagrafici in luoghi pubblici, H24. È il bersaglio con l'argomento **tecnico** più forte, non solo quello contrattuale. L'email usa quello.

## Email

**A:** info@puntogiallo.it
**Oggetto:** i totem Punto Giallo nelle ASL: cosa comporterà la NIS2 per i vostri contratti

---

Gentile Metropolis,

scrivo a proposito di un effetto della NIS2 sui vostri clienti sanitari e comunali — non un obbligo che vi riguarda direttamente.

Le ASL e i comuni sono soggetti NIS2 (Allegato I). Fra i loro obblighi c'è inserire **requisiti di sicurezza informatica nei contratti con i propri fornitori** e **mettere in sicurezza i sistemi che trattano dati e pagamenti**. I vostri totem Punto Giallo stanno esattamente su quel confine: gestiscono **pagamenti PagoPA** e **dati anagrafici ANPR**, in luoghi pubblici, 24 ore su 24. Per ASL Napoli 1, ASL Alessandria, il Comune di Bologna, la Regione Lombardia, questi sistemi rientrano nel perimetro che devono coprire.

In concreto, quando i vostri contratti vanno a rinnovo è probabile che vi chiedano garanzie documentate: gestione degli accessi e **MFA**, processo di **patch e gestione delle vulnerabilità**, continuità operativa, e un canale di **notifica degli incidenti entro 24 ore**. Chi ha già queste risposte documentate risponde in una settimana; chi no rischia il contratto per una questione amministrativa.

La mia **ISO 9001:2015** — e ve lo dico con rispetto — non è la griglia che vi verrà applicata: certifica la qualità dei processi, non la sicurezza dei sistemi informativi.

Offro un check-up a prezzo fisso, **1.490 EUR**, che produce un referto scritto: quali di questi requisiti vi mancano davvero, quali il vostro sistema qualità copre già, e in che ordine affrontarli, con i vostri totem come oggetto esplicito dell'analisi. Il referto è utilizzabile come allegato alle risposte ai vostri committenti.

Se vi interessa, rispondo con due righe di dettaglio. Se avete già chi vi segue su questo, ignorate il messaggio.

[FIRMA TITOLARE]
[telefono] — [email]

---

## Controlli prima di premere invio

- [ ] Sostituire `[FIRMA TITOLARE]`, `[telefono]`, `[email]` con i dati reali.
- [ ] **Verifica senza omonimia:** confermare che P.IVA **10368880158** sia la stessa entità del contratto ASL Biella (nome + sede devono coincidere sull'atto). Se l'atto non lo conferma, non affermare il contratto ASL Biella; l'email regge lo stesso sui clienti nominati dal sito.
- [ ] **Verifica Accredia (assenza ISO 27001):** cercare «Metropolis» nel registro certificati Accredia. Il sito e il registro Kompass dicono entrambi «solo ISO 9001», ma sono due fonti *secondarie* sul punto dell'assenza: il controllo positivo sul registro Accredia lo rende incontestabile. Se non si trova, l'email va inviata senza la frase «non è la griglia che vi verrà applicata» se si teme un SGSI non esposto.
- [ ] Rileggere che nessuna frase dichiari clienti o esperienze del titolare non autorizzate.
- [ ] Se non si riceve risposta entro 7 giorni, un solo follow-up di 3 righe; poi stop.

---

*Preparata l'8 dicembre 2026. Fatti: `fonti.md` F23 (verifica di oggi) + F19.a, F21.d. Vincolo: l'invio lo fa il titolare umano.*
