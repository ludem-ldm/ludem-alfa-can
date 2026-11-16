# Android Auto

In auto l'app si usa da Android Auto: un **cruscotto unico** che cambia colore e valori con il manettino DNA, il
**Menu** con Comandi, Funzioni, Pneumatici e Avvisi, e **tre tasti rapidi**.

Per vederla in auto l'app va installata in un modo particolare: vedi
[Guida, capitolo 5.4](../guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto).

---

## Com'è fatta la schermata

```
┌──────────────────────────────────────────────────────────────┐
│ ▌Titolo modalità   (● avviso)              [≡] [1] [2] [3]   │
│                                                              │
│ valore 1                                         valore 4    │
│ valore 2              immagine dell'auto         valore 5    │
│ valore 3                                         valore 6    │
│                                                              │
│ [ tasto 1 ][ tasto 2 ][ tasto 3 ][ pedale ]                  │
└──────────────────────────────────────────────────────────────┘
```

- **In alto a sinistra**: il nome della modalità in corsivo, con un tratto del suo colore, e accanto l'**avviso del
  momento** (se c'è).
- **In alto a destra**: **Menu** (≡) e i **tre tasti rapidi**. Android Auto li nasconde dopo qualche secondo: il
  Menu resta disegnato al suo posto, lo stato dei tasti si legge nella riga in basso.
- **Ai lati**: tre valori per lato. Nella norma il valore è **bianco**, con accanto il tratto del colore della modalità;
  fuori dalla norma valore e tratto si colorano secondo le soglie del motore: **azzurro** motore freddo, **giallo**
  attenzione, **rosso** fuori specifica.
- **Al centro**: l'immagine dell'auto con la luce del colore della modalità.
- **In basso**: un segmento per ogni tasto rapido (acceso = pieno, colorato) e la **mappa del pedale**.

### Uso con la manopola o il touch

La schermata principale non cambia mai struttura: si ridisegna solo il cruscotto. Così il cursore della manopola
resta fermo mentre i valori si aggiornano.

- Gira la manopola o spingila verso l'alto: compaiono Menu e tasti rapidi.
- Spostati sul tasto e premi per usarlo.
- Dopo qualche secondo Android Auto li nasconde di nuovo.

Con il touch screen, tocca lo schermo per far ricomparire i tasti.

---

## Il cruscotto per modalità DNA

La modalità segue il manettino:

| Manettino | Cruscotto |
|---|---|
| **N** | Natural (azzurro) |
| **A** (o modalità non letta) | Advanced Efficiency (verde) |
| **D** | Dynamic (rosso) |
| funzione rapida **RACE** attiva, in qualunque posizione | **Ludem Race** (giallo) |

### Natural

![Natural](../img/aa-natural.webp)

| Sinistra | Destra |
|---|---|
| **Consumo** (km/L; da fermo "Consumo da fermo" in L/h) | **Motore**: temperatura dell'acqua (°C) |
| **Media viaggio** (km/L) | **DPF**: intasamento (%); durante la rigenerazione "DPF · rigenera" con l'avanzamento |
| **Autonomia** (km), sotto "serbatoio N %" | **Pompa olio** (vedi sotto) |

### Advanced Efficiency

![Advanced Efficiency](../img/aa-advanced.webp)

| Sinistra | Destra |
|---|---|
| **Consumo** | **DPF** (o "DPF · rigenera") |
| **Media viaggio** | **Batteria**: carica (%), oppure tensione (V) se la carica non c'è |
| **Viaggio**: km contati (vedi sotto) | **AdBlue** (%) se l'hai attivato in Funzioni → Android Auto → AdBlue, altrimenti **Motore** (°C) |

### Dynamic

![Dynamic](../img/aa-dynamic.webp)

| Sinistra | Destra |
|---|---|
| **Coppia** (Nm) | **Velocità** (km/h) |
| **Potenza** (CV, calcolata da coppia e giri) | **Motore** (°C) |
| **Turbo** (bar) | **Pompa olio** |

### Ludem Race

![Ludem Race](../img/aa-race.webp)

Compare quando la funzione rapida **RACE** è attiva (vedi [Tasti rapidi](tasti-rapidi.md)).

| Sinistra | Destra |
|---|---|
| **Giri · marcia** | **Turbo** (bar), con il massimo |
| **Coppia** (Nm), con il massimo | **Cambio**: temperatura (°C) |
| **Potenza** (CV), con il massimo | **Pompa olio** |

I massimi si aggiornano solo mentre il cruscotto Ludem Race è a schermo (anche nel riquadro della home) e restano
finché l'app non si chiude.

### Pompa olio (in tutte le modalità)

- Valore grande: **pressione dell'olio** (bar), colorata dal controllo della pompa dell'olio (vedi
  [Notifiche](notifiche.md#pressione-olio)).
- Riga piccola sotto: **livello** (mm) · **qualità** (%) · **temperatura** (°C) dell'olio, colorata se uno dei tre è
  fuori zona.

### Consumo, media, viaggio e autonomia

- **Autonomia**: calcolata dal livello del serbatoio letto dal quadro e dai km contati dall'app dall'ultimo pieno.
  Dà un valore dopo almeno **30 km e 3 punti %** di serbatoio consumati; prima della prima misura mostra "…" e
  "media in calcolo". Un aumento di più di 5 punti viene preso come un pieno: la misura riparte e intanto l'autonomia
  usa l'ultima media trovata.
- **Viaggio** (Advanced Efficiency) conta i km solo mentre il cruscotto Natural o Advanced Efficiency è a schermo
  (anche nel riquadro della home), e riparte da zero quando l'app si chiude.
- **Consumo** e **Media viaggio**: con l'auto vera mostrano "—". Il dato di consumo letto oggi dalla centralina non è
  affidabile e l'app non lo usa; nella modalità demo i valori ci sono.

> **Limite attuale:** con l'auto vera Consumo e Media viaggio restano a "—": la lettura del consumo dalla centralina
> motore non è ancora affidabile e l'app preferisce non mostrare un numero sbagliato. Nella demo i valori ci sono.

### L'avviso accanto al titolo

Ne compare uno solo, il più importante:

| Avviso | Quando | Aspetto |
|---|---|---|
| **OLIO BASSO · FERMATI** | Pressione dell'olio in zona rossa (già filtrata) | rosso, lampeggia |
| **LAUNCH ARMATO** | Freni anteriori bloccati in attesa della coppia di soglia | rosso Alfa |
| **DYNO · ESC TC ABS OFF** | Dyno accesa fuori dalla funzione RACE (es. dopo un launch) | rosso, lampeggia |
| **DPF nn%** | Rigenerazione del DPF in corso | arancione, l'etichetta si riempie con l'avanzamento |

### La riga in basso

- Un segmento per ogni tasto rapido (tranne Parametri), nello stesso ordine dei tasti in alto. Pieno e colorato =
  acceso; in marcia sbiadito (i tasti non funzionano). Colori in [Tasti rapidi](tasti-rapidi.md#stato-acceso--spento).
- L'ultimo segmento è il **pedale**: "Pedale Comfort +25%", "Pedale originale", "Pedale Eco", "Pedale non
  collegato"… Diventa **rosso** con "Pedale bloccato" (acceleratore bloccato). Vedi [Pedale e luci](pedale-e-luci.md).

---

## Menu

Il tasto **≡** apre il Menu:

| Voce | Cosa contiene |
|---|---|
| **Comandi** | Griglia dei comandi abilitati (vedi sotto). |
| **Funzioni** | Guida, Pista, Comfort, Pedale: le stesse impostazioni del telefono. Interruttori al tocco, scelte che passano all'opzione successiva, numeri solo in lettura ("modificabile dall'app sul telefono"). ACC, HAS e specchietto in retromarcia rimandano alla procedura guidata sul telefono. Il lampeggio dei km si ferma o si ripristina con un tocco ("I km lampeggiano? Ferma il lampeggio" / "Lampeggio dei km nascosto"). Se le impostazioni non stanno in una pagina c'è "Altre impostazioni…"; senza auto collegata: "In attesa dell'auto…". |
| **Pneumatici** | Schermata delle gomme (sotto). |
| **Avvisi** | Gli stessi avvisi della home del telefono (olio, launch, rigenerazione, funzioni attive) e le centraline con errori ("N errori · N presenti" o "N errori memorizzati"). Senza niente: "Nessun avviso né errore", oppure "Nessun avviso · errori non ancora letti (dal telefono)". |

Se il Ludem Link non è collegato, toccando un comando o una funzione compare "Ludem Link: …" con lo stato del
collegamento.

### Comandi

- Titolo **"Comandi · <modalità>"** (es. "Comandi · Dynamic"); senza dati dall'auto, al posto della modalità c'è lo
  stato del collegamento.
- Una casella per ogni comando abilitato in Sistema → Modulo C1 → Comandi abilitati: Cancella errori, Dyno, ESC/TC,
  Freno anteriore, 4WD, HAS (solo con "HAS con il tasto LANE" attiva), Salva log, Azzera statistiche.
- Sotto un comando acceso compare **ATTIVO**. Per **4WD**, ATTIVO vuol dire **trazione integrale esclusa**. **HAS**
  non mostra lo stato.
- Cancella errori, Freno anteriore e Azzera statistiche chiedono conferma (Conferma / Annulla).
- Se non stanno in una pagina c'è **"Altri comandi"**.
- **Salva log** e **Azzera statistiche** ci sono sempre: non dipendono da Comandi abilitati. Finché non arrivano le
  impostazioni dalla scheda C1 compaiono solo loro.

Dettagli e avvertenze: [Impostazioni e comandi](impostazioni.md#comandi).

---

## Parametri

![Parametri in Android Auto](../img/aa-parametri.webp)

Si apre solo con il tasto rapido **Parametri** (funziona anche in marcia): non è nel Menu. Se nessuno dei tre tasti è
Parametri, sceglilo in Funzioni → Android Auto → Tasti rapidi sul telefono.

- Griglia **2 × 4** con i parametri scelti nella scheda **Parametri** del telefono (fino a 8).
- In alto: "Parametri" e quanti sono ("5 di 8").
- Ogni riquadro: nome a sinistra, valore a destra; nella norma bianco, azzurro motore freddo, giallo o rosso fuori
  zona.
- Senza parametri scelti: "Nessun parametro scelto — Si scelgono nella scheda Parametri dell'app sul telefono".
- Finché la schermata è aperta, i parametri scelti hanno la precedenza nella lettura (subito dopo quelli dell'olio).
- **←** in alto a destra per tornare al cruscotto.

---

## Pneumatici

![Pneumatici in Android Auto](../img/aa-pneumatici.webp)

- Titolo "Pneumatici" con l'esito: **REGOLARI**, **CONTROLLA** (lampeggia) o **NESSUN DATO**.
- A sinistra le gomme di sinistra, a destra quelle di destra (anteriori sopra): pressione in bar e temperatura.
- Al centro l'auto vista dall'alto, con le ruote colorate se la pressione è bassa.
- In basso l'esito in parole: "Pressioni regolari", "Controlla: anteriore destra", "Nessun dato dai sensori delle
  gomme".
- **←** per tornare.

Soglie e limiti: vedi [Telefono → Pneumatici](telefono.md#pneumatici). La lettura delle pressioni è ancora in
sviluppo: la schermata è pronta, ma finché la scheda C1 non manda le pressioni mostra NESSUN DATO.

---

## LAUNCH

![LAUNCH](../img/aa-launch.webp)

Si apre **da sola** solo quando il launch viene armato dal cruscotto, cioè col tasto rapido LAUNCH (o con un tasto
rapido Freno anteriore e la Dyno attiva). Se lo armi da Menu → Comandi → Freno anteriore la schermata non si apre:
tornando al cruscotto resta l'avviso **LAUNCH ARMATO** accanto al titolo.

**Titolo** "Launch" con la fase: **NON ARMATO**, **ARMATO** (lampeggia), **VIA!**, **FATTO**.

| Sinistra: la procedura | Destra: prima del via | Destra: dopo il via |
|---|---|---|
| **Dyno · ESC TC ABS**: ON / OFF | **Coppia** (Nm), con "rilascio N" = soglia | **0-100 km/h** (s), il cronometro |
| **Freni anteriori**: Bloccati / Liberi | **Giri** (rpm) | **Velocità** (km/h) |
| **Launch**: — / Armato / Via / Fatto | **Velocità** (km/h) | **Coppia max** (Nm) e potenza massima (CV) |

**Riga in basso**, una barra che si riempie:

| Fase | Barra | Testo |
|---|---|---|
| Non armato | vuota | "Premi LAUNCH ad auto ferma" (o "Freni bloccati: ✕ per liberarli") |
| Armato | coppia verso la soglia | "Freno premuto, dai gas · rilascio a N Nm" |
| Via | velocità verso 100 km/h | "Tieni giù fino ai 100 · N km/h" |
| Fatto | piena | "0-100 km/h in N s · ← per tornare" |

**Tasti** in alto a destra:

- **✕** (rosso): annulla. C'è solo finché i freni sono bloccati e la partenza non è avvenuta. Libera i freni
  anteriori e spegne la Dyno; se la funzione RACE è attiva la Dyno resta accesa.
- **←**: torna al cruscotto.

Il cronometro parte quando i freni anteriori vengono rilasciati e si ferma a 100 km/h. Se i 100 km/h non arrivano
entro 30 secondi la misura viene abbandonata.

> [!WARNING]
> Durante il launch la Dyno è accesa: ESC, TC e ABS sono spenti. Solo in pista o in aree chiuse, a tuo rischio.

---

## Riquadro nella home di Android Auto

![Riquadro nella home di Android Auto](../img/aa-riquadro.webp)

Quando l'app compare nel riquadro della schermata principale di Android Auto, mostra il cruscotto in piccolo, con la
stessa struttura e gli stessi colori:

- titolo della modalità con l'avviso in breve ("OLIO BASSO", "LAUNCH ARMATO", "DYNO", "DPF 40%");
- l'immagine dell'auto;
- **4 valori** su una fila:

| Modalità | Valori |
|---|---|
| Natural | Consumo, Autonomia, Motore, Pompa olio |
| Advanced Efficiency | Consumo, Media viaggio, DPF, Batteria |
| Dynamic | Coppia, Potenza, Turbo, Pompa olio |
| Ludem Race | Giri e marcia, Coppia, Turbo, Pompa olio |

- la riga dei tasti rapidi e del pedale (il pedale senza la parola "Pedale", es. "Comfort +25%").

Nel riquadro non c'è niente da scegliere.

---

## Senza dati dall'auto

![Senza dati](../img/aa-offline.webp)

Quando l'auto non manda dati, al posto del cruscotto compaiono:

- in alto a sinistra il **logo animato**, che indica lo stato del collegamento come nella home del telefono (grigio
  spento, onde in sequenza durante la ricerca, auto grigia se il Ludem Link è collegato ma l'auto non risponde);
- l'immagine dell'auto attenuata, con il colore dell'**ultima modalità vista**;
- il **motivo** in chiaro e l'ora dell'ultimo dato:

| Messaggio | Suggerimento |
|---|---|
| L'auto non risponde | Accendi il quadro o apri l'auto |
| Nessun dato dal bus dell'auto | Il modulo C1 risponde ma il bus è addormentato |
| Bluetooth del telefono spento | Accendilo per collegarti al Ludem Link |
| Ricerca del Ludem Link… | Il modulo si sveglia con l'auto aperta |
| Connessione al Ludem Link… | — |
| Inserisci il PIN sul telefono | Prima associazione con il Ludem Link |
| Permessi Bluetooth mancanti | Apri l'app sul telefono per concederli |
| Collegamento fermo | — |

Lo stesso schema, più piccolo, compare anche nel riquadro della home.

---

## Messaggi e notifiche in auto

- I messaggi brevi della scheda C1 ("Impostazioni salvate", "Ferma l'auto per questo comando", "Launch: freni
  rilasciati"…) e gli esiti dei tasti rapidi ("RACE attivato") compaiono come **avvisi a comparsa** di Android Auto.
- Le notifiche dell'app (rigenerazione DPF, parametri fuori specifica, pneumatici, salute…) arrivano anche in
  Android Auto. Elenco completo: [Notifiche e avvisi](notifiche.md).
- Il problema del momento resta sempre in vista accanto al nome della modalità, sul cruscotto e nel riquadro della
  home di Android Auto:

| Rigenerazione DPF | Dyno accesa fuori da RACE | Launch armato |
|---|---|---|
| ![Rigenerazione DPF in corso](../img/aa-dpf.webp) | ![Dyno accesa](../img/aa-dyno.webp) | ![Launch armato](../img/aa-launch-armato.webp) |

<p align="center"><img src="../img/aa-riquadro-dpf.webp" width="40%" alt="Riquadro della home di Android Auto con la rigenerazione DPF"></p>

*Situazioni ricreate in modalità demo.*

## Collegamento e chiusura

- Finché Android Auto mostra l'app, il collegamento con il Ludem Link resta attivo anche se sul telefono l'app è
  chiusa.
- A fine Android Auto l'app si chiude da sola (servizio, notifica e schermata), anche senza apertura automatica.
  Con l'[apertura automatica](telefono.md#apertura-automatica) si chiude anche quando ti allontani dall'auto senza
  Android Auto attivo.
- L'app compare tra quelle di navigazione di Android Auto, ma il tuo navigatore resta quello di sempre.
