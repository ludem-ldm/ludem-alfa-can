# Salute dell'auto

![Salute dell'auto](../img/salute.webp)

La Salute mette insieme due cose:

- il **diario della manutenzione**, scritto da te (interventi, km, costi);
- lo **storico** che l'app registra da sola a ogni viaggio (olio, rigenerazioni del DPF, batteria, errori).

Incrociandoli, l'app trova i segnali da controllare e ti avvisa a fine viaggio.

Si apre dalla home: riga **Salute**, oppure toccando i numeri **km** o **Salute** in alto.

> [!NOTE]
> L'app registra lo storico **solo quando è collegata all'auto** (Android Auto o app aperta). Le soglie dell'analisi
> sono valori di partenza pensati per la Giulia 2.2 diesel: si tarano con i dati della tua auto.

---

## Nella home

- Numero **km**: i km dell'auto ("km" se letti dal quadro, "km stimati" se scritti a mano, "km da scrivere" se
  mancano).
- Numero **Salute**: "OK" se non c'è niente da controllare, altrimenti quante cose ("2 da controllare"), in arancione
  o rosso.
- Riga **Salute**: il problema più importante, oppure la prossima scadenza ("Olio e filtro olio: tra 3.200 km"),
  oppure "Scrivi i km del quadro per le scadenze".

---

## Pagina Salute

In alto: "Nessun problema trovato", "1 cosa da controllare" o "N cose da controllare".

### Km dell'auto

La prima riga mostra i km di oggi.

- Se l'auto li manda: "N km letti dal quadro il … + quelli contati dall'app da allora". L'app legge il
  contachilometri del quadro con l'app in primo piano e nel primo minuto di motore acceso.
- Altrimenti: "Stima: N km scritti il … + quelli contati dall'app · tocca per correggere". Tocca e scrivi quelli che
  leggi adesso sul quadro.
- L'app conta i km integrando la velocità, solo mentre è collegata.
- Salvare un intervento con i km aggiorna anche i km dell'auto (se è il più recente e i km non vengono dal quadro).

### Quadro

Cinque aree, ognuna con un pallino colorato (verde, giallo, rosso; grigio senza dati):

| Area | Cosa guarda |
|---|---|
| **Manutenzione** | Scadenze del diario. |
| **Motore e olio** | Livello, qualità e pressione dell'olio nel tempo. |
| **Filtro antiparticolato** | Frequenza e completamento delle rigenerazioni. |
| **Batteria** | Carica all'avviamento. |
| **Centraline** | Errori presenti e ricorrenti. |

Sotto ogni area compaiono i problemi trovati: titolo, spiegazione e "Da:" (da quali dati viene). Senza problemi l'area
dice "Nessun segnale" (nessun dato) oppure "Da completare: vedi sotto" (mancano dati del diario, es. un intervento non
registrato).

### Scadenze

Una riga per ogni voce di manutenzione:

| Voce | Intervallo predefinito |
|---|---|
| Olio e filtro olio | 15.000 km |
| Revisione | 24 mesi |
| Filtro aria, Filtro abitacolo, Filtro gasolio, Liquido freni, Pastiglie e dischi, Batteria, Pneumatici, AdBlue, Altro | nessuno: lo imposti tu |

- Tocca una voce per impostare l'intervallo: **ogni quanti km**, **ogni quanti mesi**, o tutti e due (vale il primo
  che arriva).
- La scadenza parte dall'ultimo intervento registrato nel diario per quella voce.
- Colori: **giallo** quando mancano 1.000 km o 30 giorni o meno ("in scadenza"), **rosso** quando è passata
  ("scaduto").
- Testi: "tra 3.200 km · tra 4 mesi · ogni 15.000 km" (la riga ricorda sempre l'intervallo), "scaduto da 500 km ·
  ogni 15.000 km", "Ogni 15.000 km · registra l'ultimo intervento", "Nessuna scadenza · tocca per impostarla" (o
  "Ultimo: … · nessuna scadenza" se c'è un intervento ma nessun intervallo).

### Diario

**Aggiungi intervento** apre la scheda dell'intervento:

- **Quando**: data (calendario) e **km del quadro** (proposti quelli attuali).
- **Cosa è stato fatto**, una o più voci:
  - Motore: Olio e filtro olio, Filtro aria, Filtro gasolio, AdBlue;
  - Freni e abitacolo: Pastiglie e dischi, Liquido freni, Filtro abitacolo;
  - Altro: Batteria, Pneumatici, Revisione, Altro.
- **Dettagli**: costo (€) e note (officina, ricambi, olio usato…, fino a 300 caratteri).
- **Salva** si attiva dopo aver scelto almeno una voce. Da un intervento già salvato: **Elimina intervento** (le
  scadenze si ricalcolano).

Se salvi un **nuovo** intervento con il cambio olio fatto negli ultimi 3 giorni, l'app azzera il riferimento della
pressione dell'olio e lo reimpara con l'olio nuovo (vedi [Telefono → Olio](telefono.md#olio)). Modificare un intervento
già salvato non lo azzera.

L'elenco del diario mostra per ogni intervento le voci, la data, i km, il costo e le note.

### Storico

Riga **Storico** in fondo ("N giorni · N rigenerazioni · N errori visti"). Apre tre elenchi:

| Elenco | Cosa contiene |
|---|---|
| **Giorni di guida** | Per ogni giorno: km fatti, livello olio (mm), pressione olio al minimo (bar), qualità olio (%), carica batteria all'avvio (%). |
| **Rigenerazioni DPF** | Data, durata, esito (**completata**, **interrotta**, **fine non vista**), km dalla precedente. |
| **Errori visti** | Codice e centralina, da quando, in quanti giorni è stato visto, quante volte è tornato dopo una cancellazione, quando è stato cancellato. Lo storico parte dalle letture in Errori centraline. |

---

## Cosa registra l'app

Solo con dati veri dal bus dell'auto (mai nella demo, che ha un suo diario separato):

| Dato | Come |
|---|---|
| **Km** | Velocità integrata nel tempo (le pause del collegamento non contano). |
| **Livello olio** | Media della giornata, al minimo, auto ferma, olio ad almeno 75 °C. |
| **Pressione olio al minimo** | Come sopra. |
| **Qualità olio** | Il valore più basso letto nella giornata (stima della centralina motore). |
| **Carica batteria all'avviamento** | A ogni avviamento la prima lettura nel primo minuto di motore acceso; per il giorno resta la più bassa di queste. |
| **Rigenerazioni DPF** | Inizio, fine, avanzamento massimo. **Completata** se l'avanzamento arriva almeno al 90 % (o, senza avanzamento, se il motore gira ancora alla fine); **interrotta** altrimenti; **fine non vista** se il collegamento si è perso. |
| **Errori** | Da ogni lettura in Errori centraline. Un errore che ricompare più di 10 minuti dopo una cancellazione conta come "tornato". |

L'app tiene fino a 400 giorni, 200 rigenerazioni e 200 errori.

---

## Analisi: cosa controlla e con quali soglie

| Segnale | Quando compare | Livello |
|---|---|---|
| **… in scadenza / … scaduto** | Scadenza entro 1.000 km o 30 giorni / superata. | giallo / rosso |
| **Livello olio in aumento: possibile gasolio nell'olio** | Livello salito di 4 mm o più dall'ultimo cambio olio (media dei primi 3 giorni con dati contro gli ultimi 3). Cita quante rigenerazioni sono state interrotte. | giallo; rosso da 8 mm |
| **L'auto consuma olio** | Livello sceso di 4 mm o più dall'ultimo cambio; con più di 200 km indica i mm ogni 1000 km. | giallo |
| **Qualità olio bassa** | Ultima qualità letta sotto il 30 %. | giallo; rosso sotto il 15 % |
| **Pressione olio al minimo in calo nel tempo** | Media degli ultimi 5 giorni con dati più bassa di 0,3 bar o più rispetto ai primi 5 dopo il cambio olio. | giallo |
| **Rigenerazioni sempre più frequenti** | Servono almeno 6 rigenerazioni con i km dalla precedente. Km medi tra le ultime 5 sotto il 70 % della media delle precedenti (fino a 5). | giallo |
| **Rigenerazioni ravvicinate** | Le ultime 3 a meno di 150 km l'una dall'altra in media. | giallo |
| **Rigenerazioni interrotte** | Almeno 2 delle ultime 3 non finite. Consiglio: alla prossima continua a guidare 15-20 minuti fuori città. | giallo |
| **Batteria poco carica all'avviamento** | Media degli ultimi 3 giorni sotto il 60 % (dall'ultima sostituzione della batteria). | giallo |
| **Carica all'avviamento in calo** | Media degli ultimi 3 giorni più bassa di 10 punti o più rispetto ai giorni precedenti (fino a 30), solo se è ancora almeno al 60 % (sotto c'è già l'avviso precedente). Servono almeno 10 giorni con il dato. | giallo |
| **Errore presente: …** | Errore presente nell'ultima lettura delle centraline. | giallo |
| **Errore ricorrente: …** | Errore tornato dopo una cancellazione. | giallo |

Per livello, consumo e pressione dell'olio l'app usa i dati dall'ultimo **cambio olio** registrato; per la batteria
quelli dall'ultima **sostituzione della batteria**. Senza interventi registrati usa tutto lo storico.

---

## Avvisi

A **fine viaggio** (quando il motore si spegne) l'app rifà l'analisi e manda una notifica per ogni segnale **nuovo o
peggiorato** (da giallo a rosso). Un segnale già notificato non viene ripetuto; se sparisce e poi torna, viene
notificato di nuovo. Vedi [Notifiche](notifiche.md#salute-dellauto).

---

## Salvataggio

Diario e storico stanno nel telefono. Con **Sistema → Dati dell'app → Esporta dati** finiscono in un file, che
**Importa dati** rimette su un'altra installazione (vedi [Telefono → Dati dell'app](telefono.md#dati-dellapp)).
