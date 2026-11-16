# Pedale e luci ambiente

Il Ludem Link comanda via Bluetooth due accessori facoltativi:

- il **modulo pedale** (quello supportato è il **Pedal Sprint UV**): cambia la risposta dell'acceleratore e lo può
  bloccare ad auto parcheggiata;
- le **luci ambiente** (supportate le **ZNOOZ Symphony**): colore che cambia con il manettino DNA.

La **funzione pedale** è stata ideata usando il modulo pedale, fatto comunicare con Ludem Alfa Can: il Ludem Link
parla col modulo via Bluetooth e gli manda la mappa giusta per la modalità DNA, il blocco e lo sblocco
dell'acceleratore, mentre l'app e Android Auto lo comandano e ne mostrano lo stato.

Nell'app si chiamano solo "modulo pedale" e "luci ambiente". Per abbinarli al Ludem Link vedi
[Guida, capitolo 4](../guida/04-ludem-link.md): il Ludem Link abbina da solo il primo modulo pedale che trova, mentre
l'indirizzo delle luci si imposta dalla sua seriale con `SET Z MAC`.

---

## Pedale

![Pedale](../img/pedale.webp)

Si apre da **Funzioni → Pedale** (sezione "Pedale e luci"). Il tasto rotondo **Pedale** della home blocca e sblocca il pedale
con un tocco e sotto mostra la risposta in uso (es. "Comfort +25%") oppure "Bloccato".

### Stato

La prima riga dice se il **modulo pedale** è collegato al Ludem Link e cosa sta facendo:

- "Modulo pedale non collegato — L'ESP32 lo cerca e si ricollega da solo";
- "Applicazione … in corso…";
- "Firmware N · in attesa della mappa";
- la modalità in uso con il valore e l'esito: **verificata sul modulo**, **non confermata**, oppure **inviata, il
  modulo non conferma**.

Modalità che il modulo può avere: Acceleratore disattivato (bloccato), Eco, Comfort, Sport, Race, Neutra.

### Pedale sbloccato

Interruttore **Pedale sbloccato**:

- acceso: "Il modulo segue la mappa scelta";
- spento: "Antifurto: l'auto non accelera. Si sblocca col telefono o con il codice dal volante" (senza codice nella
  scheda C1: "… Si sblocca col telefono"). È il testo dell'app: il blocco è un deterrente, vedi
  [Blocco dell'acceleratore](#blocco-dellacceleratore).

Sotto c'è la riga **Codice di sblocco dal volante**: compare solo se il firmware della scheda C1 gestisce il codice, e
dice "In preparazione…" (non si può toccare) finché l'app non ha letto il codice dalla scheda.

### Mappa

| Impostazione | Valori | Cosa fa |
|---|---|---|
| **Mappa pedale** | Off · Auto (DNA) · Bypass · All Weather · Natural · Dynamic · Race | **Off**: pedale originale. **Auto (DNA)**: la mappa segue il manettino. **Bypass**: mappa neutra, risposta originale. **All Weather** la più morbida, **Natural**, **Dynamic** più pronta, **Race** la più pronta: mappe fisse. |
| **Potenza pedale** | da −10 a +10, passi di 2 | Più o meno risposta. Agisce solo sulle posizioni del manettino lasciate in "Automatica"; se nessuna è in Automatica, la riga non compare. |

Con "Mappa pedale" su **Auto** e la **Dyno** accesa (funzioni rapide RACE e LAUNCH), il pedale passa alla mappa
**Race**.

La mappa viene mandata al modulo pedale e **riletta per verificarla**.

### Risposta per posizione del manettino

Quattro righe: **Natural**, **All Weather**, **Dynamic**, **Race**. Per ognuna scegli il tipo di risposta:

| Tipo | Valore | Effetto |
|---|---|---|
| **Automatica** | — | La risposta di serie del sistema, regolabile con "Potenza pedale". |
| **Spinta** | 1–100 | Il pedale risponde prima: più è alta, più gas arriva di colpo appena lo sfiori e più secco è il rilascio. Sotto lo slider: "Colpo alla partenza: circa N % di gas" (circa 0,4 punti di gas per ogni punto di spinta). |
| **Morbida** | 1–50 ("Dolcezza") | Nessun colpo alla partenza; alzando il valore il primo tratto diventa più dolce dell'originale. |

La scelta è salvata nel **Ludem Link** e si applica quando giri il manettino (subito, se è la posizione in uso).
Serve il Ludem Link aggiornato: altrimenti la pagina dice "Per scegliere la risposta di ogni posizione serve il Ludem
Link aggiornato".

### Etichetta del pedale

La stessa scritta compare nella home del telefono e nella riga in basso del cruscotto di Android Auto:

| Scritta | Significato |
|---|---|
| Pedale Comfort +25% / Sport +50% / Race +80% | Risposta aumentata del valore indicato. |
| Pedale originale | Risposta di serie. |
| Pedale Eco | Risposta morbida. |
| **Pedale bloccato** (rossa) | Acceleratore bloccato: l'auto non accelera. |
| Pedale non collegato | Il Ludem Link non vede il modulo pedale. |
| Pedale spento / Pedale attivo | Stato del modulo senza una mappa nota. |

---

## Blocco dell'acceleratore

Il blocco dell'acceleratore è un **deterrente**, non un antifurto. Il modulo pedale non chiede un abbinamento
protetto: chi conosce il sistema può sbloccarlo con l'app ufficiale del modulo. È un ostacolo in più: usalo
**insieme a un antifurto vero**, non al suo posto. Nell'app compare con la scritta "Antifurto".

- **Quando si blocca**: spegnendo il quadro **ad auto ferma**, l'acceleratore si blocca e resta bloccato anche a
  quadro spento. **Non si blocca mai in marcia.**
- **Come si sblocca**:
  1. **col telefono**: si sblocca da solo quando il tuo telefono, abbinato col PIN, si collega al Ludem Link. Con
     l'[apertura automatica](telefono.md#apertura-automatica) succede appena arrivi in auto;
  2. **col codice dal volante**, senza telefono (sotto);
  3. **col telefono anche se il Ludem Link non risponde**: con l'app in uso (notifica fissa presente oppure Android
     Auto aperto), fuori dalla demo, e il Ludem Link assente da 30 secondi, il telefono si collega direttamente al
     modulo pedale e lo sblocca. Se non riesce riprova ogni 60 secondi; dopo uno sblocco riuscito non riprova finché
     il Ludem Link non torna. Arriva la notifica "Pedale sbloccato dal telefono". Serve che il Ludem Link abbia già
     fatto conoscere all'app il modulo pedale almeno una volta.
- Dal telefono puoi anche bloccarlo e sbloccarlo a mano: interruttore **Pedale sbloccato** o tasto rotondo **Pedale**
  nella home.

> [!IMPORTANT]
> Prima di aggiornare il firmware delle schede o di spegnere il Bluetooth del telefono, assicurati di conoscere il tuo
> codice di sblocco dal volante.

### Codice di sblocco dal volante

![Codice di sblocco](../img/codice.webp)

Un **codice personale** di **4–6 pressioni** sui tasti della leva del cruise control: **+**, **−**, **RES**,
**CC on**.

- **Chi lo sceglie**: al primo collegamento, se la scheda C1 non ha ancora un codice, l'app ne sceglie uno
  **casuale** (5 pressioni, con almeno due tasti diversi).
- **Dove si vede e si cambia**: **Funzioni → Pedale → Codice di sblocco dal volante**. Nella finestra tocca i tasti
  nell'ordine, **Cancella** toglie l'ultimo, **Casuale** ne propone uno nuovo, **Salva** lo scrive nella scheda C1.
  Il registro eventi annota solo "Codice di sblocco dal volante creato: lo trovi in Funzioni → Pedale", senza la
  sequenza.
- **Come si usa**: ad **auto ferma** e **quadro acceso**, premi in sequenza i tasti del codice sulla leva del cruise
  control, con al massimo **3 secondi** tra uno e l'altro. Il quadro **lampeggia due volte** e compare il messaggio
  "Acceleratore sbloccato dal volante".
- **Se sbagli**: la scheda C1 confronta sempre le ultime pressioni, quindi basta ridigitare il codice. Dopo **20
  sequenze sbagliate** la leva viene ignorata per **10 minuti**.
- Il codice è salvato nella scheda C1. **Annotalo**: senza telefono è il modo per sbloccare il pedale.

---

## Luci ambiente

![Luci ambiente](../img/luci.webp)

Si apre da **Funzioni → Luci ambiente** (sezione "Pedale e luci") oppure dal tasto rotondo **Luci** della home (acceso in giallo
quando le luci sono collegate).

### Anteprima

In alto c'è la foto di un abitacolo con le luci accese, ricolorata con il colore e la luminosità attuali. In alto a
destra, sopra la foto: la modalità mostrata, oppure "Anteprima Dynamic" mentre regoli un colore, o "… · DNA non letta"
se l'auto non manda la modalità.

### Regolazioni

| Regolazione | Valori | Effetto |
|---|---|---|
| **Luminosità** | 1–100 % | Luminosità di tutte le luci. |
| **Colore per modalità DNA**: Natural, Advanced, Dynamic, Race | tinta 0–359° | Colore usato in quella modalità. Il pallino accanto mostra la tinta. |

- Mentre muovi uno slider l'anteprima mostra il colore scelto per qualche secondo, poi torna alla modalità attuale.
- Il colore cambia da solo quando giri il manettino DNA.
- Le regolazioni sono salvate nel Ludem Link.
- Senza Ludem Link la pagina dice "In attesa del Ludem Link"; se le luci non rispondono, "Non collegate".

- Il colore **Race** si usa solo quando il manettino è in posizione Race (sulle versioni che ce l'hanno), non con la
  funzione rapida RACE.
