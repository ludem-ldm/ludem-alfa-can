# Notifiche e avvisi

![Notifiche](../img/notifiche.webp)

L'app ti avvisa in quattro modi:

| Dove | Cosa |
|---|---|
| **Notifiche** del telefono | Rigenerazione DPF, parametri fuori specifica, pneumatici, olio, pedale, salute, alcuni eventi della scheda C1. Arrivano **anche in Android Auto**. |
| **Avvisi** nella home del telefono e in Android Auto (Menu → Avvisi) | Le cose attive in questo momento: olio, launch, rigenerazione, errori, funzioni accese. |
| **Avviso accanto al titolo** del cruscotto di Android Auto | Il più importante del momento. |
| **Messaggi brevi** (in basso sul telefono, a comparsa in Android Auto) | Risposte della scheda C1 ed esiti dei comandi. |

Per le notifiche serve il permesso **Notifiche**, chiesto al primo avvio (Android 13 e successivi). Senza, l'app
funziona lo stesso ma le notifiche non compaiono.

> [!NOTE]
> Notifiche e avvisi si basano su dati veri dal bus dell'auto. Se la scheda C1 risponde ma il bus è addormentato
> (auto chiusa, banco), l'app non avvisa: i valori in memoria potrebbero essere vecchi.

---

## Canali delle notifiche

Nelle impostazioni di Android, l'app ha due canali:

| Canale | Importanza | Contenuto |
|---|---|---|
| **Collegamento auto** | bassa (silenziosa) | La notifica fissa del collegamento. |
| **Avvisi auto** | alta | Tutte le altre notifiche di questa pagina. |

Toccando una notifica si apre l'app.

---

## Notifica del collegamento

Sempre presente mentre l'app è attiva (anche in secondo piano o a schermo spento). Titolo "Ludem Alfa Can"; il testo
dice lo stato:

- "Avvio…" appena parte;
- "Spento", "Ricerca Ludem Link…", "Connessione…", "Pairing — inserisci il PIN", "Bluetooth spento",
  "Permessi Bluetooth mancanti";
- "Connesso — l'auto non risponde";
- "Connesso — nessun dato dall'auto";
- "Auto connessa · Dynamic" (con la modalità DNA).

Il pulsante **Esci** ferma il servizio dell'app: la notifica sparisce e il collegamento con il Ludem Link si ferma.
Se Android Auto è aperto il collegamento resta per l'auto. La schermata dell'app, se era aperta, non si chiude.

---

## Notifiche "Avvisi auto"

### Rigenerazione DPF

| Notifica | Quando |
|---|---|
| **Rigenerazione DPF in corso** — "40 % · 6 min" | Appena l'auto inizia una rigenerazione. Resta fissa e si aggiorna con l'avanzamento (barra) e la durata, senza suonare a ogni aggiornamento. |
| **Rigenerazione DPF interrotta** — "Motore spento: guida ancora qualche minuto" | Se spegni il motore durante la rigenerazione (una volta per rigenerazione). Nel testo della notifica in corso compare anche "motore spento". |
| **Rigenerazione DPF terminata** — "Durata N min" | Quando la rigenerazione è finita da 10 secondi. |

Durante la rigenerazione l'app legge da sola l'avanzamento, anche se non è tra i tuoi parametri. Con l'impostazione
**Avviso rigenerazione sul quadro** (Funzioni → Guida) anche il quadro accende la spia del filtro e suona all'inizio.

### Parametri fuori specifica

Titolo: nome e valore, per esempio **"Temperatura acqua: 112 °C"**, testo **"Fuori specifica"**.

Arriva quando un valore resta in **zona rossa**:

| Grandezza | Rosso (fuori specifica) | Attesa prima della notifica |
|---|---|---|
| Pressione olio | sotto 1,5 bar a motore acceso | già filtrata (vedi sotto) |
| Temperatura acqua | oltre 110 °C | 5 s |
| Temperatura cambio | oltre 120 °C | 5 s |
| Temperatura gas di scarico | oltre 830 °C | 5 s |
| Intasamento DPF | oltre 150 % | 5 s |
| Carica batteria | sotto 50 % | 5 s |
| Livello AdBlue | sotto 10 % | 5 s |
| Livello olio | sotto 45 mm o oltre 78 mm | 30 s |
| Qualità olio | sotto 15 % | 30 s |

- Vale solo per i valori che l'app sta leggendo in quel momento (i tuoi parametri, quelli del cruscotto, l'olio, che
  si legge sempre).
- Una notifica per grandezza. Si riarma dopo 10 secondi fuori dal rosso.
- Le soglie sono per la Giulia 2.2 diesel con cambio automatico a 8 marce.

### Pressione olio

La pressione dell'olio si controlla **sempre**, con due controlli:

1. **Livello filtrato** contro i falsi allarmi: nessun giudizio nei primi 10 secondi dopo l'avviamento; **rosso**
   sotto 1,5 bar solo se dura 2 secondi, **giallo** sotto 2,0 bar solo se dura 5 secondi. Il rosso fa partire la
   notifica "Pressione olio: … — Fuori specifica", l'avviso in home e "OLIO BASSO · FERMATI" sul cruscotto.
2. **Riferimento personale**: l'app impara la pressione al minimo a olio caldo (70–110 °C) per fasce di 10 °C. Impara
   solo al minimo stabile: motore acceso da almeno 2 minuti, auto ferma, giri tra 600 e 1000 da almeno 5 secondi.
   Prende un valore al secondo; con circa 5 minuti di minimo in una fascia il riferimento di quella fascia è pronto.
   Poi confronta il minimo dell'ultimo minuto con il riferimento: se cala di **0,4 bar o più** arriva la notifica
   **"Pressione olio in calo"** — "1,9 bar al minimo, di solito 2,4" (una volta per avviamento).

Il riferimento si vede e si azzera in **home → Olio** (vedi [Telefono](telefono.md#olio)).

### Pneumatici

**"Controllare pressione pneumatici"** — "Ant. dx 2,1 bar" (le gomme basse con la pressione).

- Arriva dopo 30 secondi di pressione bassa (i sensori trasmettono a intervalli).
- Si ripete solo dopo che le gomme sono rimaste a posto per 10 minuti.
- Soglie in [Telefono → Pneumatici](telefono.md#pneumatici).

### Pedale sbloccato dal telefono

**"Pedale sbloccato dal telefono"** — "Il Ludem Link non risponde: il pedale è stato sbloccato direttamente.
Controlla alimentazione e collegamenti."

Arriva quando il Ludem Link manca da più di 30 secondi e il telefono è riuscito a sbloccare direttamente il modulo
pedale (vedi [Pedale e luci](pedale-e-luci.md#blocco-dellacceleratore)). Succede solo:

- con l'app in uso (servizio attivo, cioè la notifica fissa presente, oppure Android Auto aperto);
- fuori dalla modalità demo;
- se il Ludem Link ha già fatto conoscere all'app il modulo pedale almeno una volta.

Se non riesce riprova ogni 60 secondi. Dopo uno sblocco riuscito non riprova più finché il Ludem Link non torna.

### Salute dell'auto

A **fine viaggio** (motore spento) l'app rifà l'analisi della [Salute](salute.md) e manda una notifica per ogni
cosa **nuova o peggiorata**: titolo e spiegazione come nella pagina Salute. Esempi:

- "Olio e filtro olio in scadenza" / "… scaduto"
- "Livello olio in aumento: possibile gasolio nell'olio"
- "L'auto consuma olio", "Qualità olio bassa: 25%"
- "Pressione olio al minimo in calo nel tempo"
- "Rigenerazioni sempre più frequenti", "Rigenerazioni ravvicinate", "Rigenerazioni interrotte"
- "Batteria poco carica all'avviamento", "Carica all'avviamento in calo"
- "Errore presente: P0401", "Errore ricorrente: …"

Una cosa già notificata non viene ripetuta finché non peggiora (da giallo a rosso). Non arrivano mai in marcia.

### Eventi della scheda C1

Tre eventi diventano anche notifica (titolo: nome dell'app):

- **"Errori cancellati"** — a fine cancellazione degli errori.
- **"Nessuna centralina trovata: errori non cancellati"** — "Cancella tutti" ha fatto prima la ricerca e non ha
  trovato centraline.
- **"Errore di scrittura in flash"** — la scheda C1 non è riuscita a salvare le impostazioni.

---

## Avvisi nella home e in Android Auto

Nella home del telefono, sezione **Avvisi** (compare solo se c'è qualcosa), e in Android Auto **Menu → Avvisi**.
Dal più grave:

| Avviso | Quando |
|---|---|
| **Pressione olio bassa** — "Fermati e controlla" | Pressione in rosso (filtrata). |
| **Pressione olio sotto la norma** | Pressione in giallo (filtrata). |
| **Launch armato** — "Freni anteriori bloccati fino alla coppia di soglia" | Launch armato. |
| **Rigenerazione DPF in corso** — "Se possibile continua a guidare" | Rigenerazione in corso. |
| **Errori presenti: Motore** (o "in N centraline") — "Dall'ultima lettura" | L'ultima lettura ha trovato errori presenti. Sul telefono si tocca per aprire Errori centraline. In Android Auto le centraline con errori sono elencate una per una. |
| **Funzioni attive** — "Dyno · ESC/TC race · Q4 disinserito · Valvola aperta · Freno anteriore" | Una o più funzioni accese. "Valvola aperta" è la valvola di scarico, solo sulle auto che ce l'hanno (funzione non mostrata nell'app). "Freno anteriore" non compare con il launch armato (c'è già l'avviso "Launch armato"). |

## Avviso sul cruscotto di Android Auto

Uno solo, accanto al titolo: **OLIO BASSO · FERMATI**, **LAUNCH ARMATO**, **DYNO · ESC TC ABS OFF**, **DPF nn%**.
Dettagli in [Android Auto](android-auto.md#lavviso-accanto-al-titolo).

---

## Messaggi brevi

Sul telefono compaiono in basso per qualche secondo; in Android Auto come avviso a comparsa.

**Dalla scheda C1:**

| Messaggio | Significato |
|---|---|
| Ferma l'auto per questo comando | Comando rifiutato: auto in movimento. |
| Attiva prima la Dyno | Il freno anteriore richiede la Dyno accesa. |
| Impostazioni salvate | Le modifiche sono state scritte nella scheda C1. |
| Errore di scrittura in flash | Salvataggio non riuscito. |
| Funzione disabilitata: … | Comando disattivato in Sistema → Modulo C1 → Comandi abilitati. |
| Launch: freni rilasciati | Coppia di soglia raggiunta, via. |
| Errori cancellati | Fine della cancellazione. |
| Nessuna centralina trovata: errori non cancellati | La ricerca fatta prima di "Cancella tutti" non ha trovato centraline: niente è stato cancellato. |
| Impostazione non valida: … | La scheda C1 ha rifiutato il valore. |
| Multiecuscan: PC scollegato / chiuso: 10 minuti senza comandi / nessun PC collegato / disattivato | Fine della sessione Multiecuscan e motivo. |
| Non disponibile con Multiecuscan attivo | Durante la sessione Multiecuscan comandi e impostazioni sono sospesi. |
| Acceleratore sbloccato dal volante | Il codice di sblocco dal volante è stato accettato. |

**Dall'app:**

- tasti rapidi: "RACE attivato", "RACE disattivato" (con il nome della funzione o del comando), "LAUNCH interrotto: …",
  "… non confermato", "Auto non collegata";
- ✕ nella schermata LAUNCH: "Launch disattivato" quando libera freni e Dyno, oppure "Launch interrotto: …" se un
  comando non va a buon fine; con la funzione RACE attiva libera solo i freni: "Freno anteriore disattivato";
- dati dell'app: "Dati esportati", "Esportazione non riuscita", "Il file non è un backup di Ludem Alfa Can",
  "Importazione non riuscita".

---

## Registro eventi

Tutto quello che succede (comandi, avvisi, collegamento, eventi del Ludem Link) finisce anche nel **Registro eventi**:
home → Officina → Registro eventi. Vedi [Telefono](telefono.md#registro-eventi).
