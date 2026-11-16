# Multiecuscan dalla scheda C1

Con un tocco nell'app la scheda **C1** diventa un'**interfaccia ELM327** sulla sua porta USB-C. Colleghi il portatile,
apri **Multiecuscan** e lavori sulle centraline dell'auto come con un'interfaccia comprata a parte. Non serve nessun
cavetto in più: la C1 gira da sola le richieste alle schede **C2** e **BH**, quindi raggiungi le centraline di **tutte
e tre le linee** CAN dalla stessa presa USB.

L'app ti guida in 6 passi: collegare il PC, attivare l'interfaccia, lavorare, chiudere e rimettere tutto com'era.

<p align="center">
  <img src="../img/officina.webp" width="30%" alt="Multiecuscan: primo passo della procedura">
  <img src="../img/mes-attesa.webp" width="30%" alt="Multiecuscan: interfaccia accesa, in attesa del PC">
  <img src="../img/mes-attiva.webp" width="30%" alt="Multiecuscan: sessione attiva">
</p>
<p align="center"><em>Il primo passo, l'attesa del PC e la sessione attiva.</em></p>

---

## A cosa serve

Multiecuscan è un programma per PC per la diagnosi delle auto del gruppo. Con la C1 come interfaccia puoi:

- leggere e cancellare gli errori con tutti i dettagli che il programma conosce;
- vedere i parametri dal vivo di una centralina;
- fare attivazioni e prove dei componenti, regolazioni e tarature previste dal programma;
- cambiare la **configurazione** delle centraline, per esempio con l'**allineamento proxi**.

Due funzioni dell'app chiedono proprio una modifica con Multiecuscan, e le loro procedure guidate hanno il pulsante
**Apri Multiecuscan** che porta qui:

| Funzione dell'app | Cosa va fatto con Multiecuscan |
|---|---|
| ACC con i tasti del cruise | Allineamento proxi con **Adaptive Cruise Control abilitato** e **Cruise Control normale disabilitato**. |
| HAS con il tasto LANE | HAS abilitato nell'allineamento proxi: **byte 166, bit 2 a 1** (`xxxxx1xx`). |

Dettagli delle due procedure: [L'app sul telefono → Procedure guidate](telefono.md#procedure-guidate).

Per leggere e cancellare gli errori **non serve il PC**: lo fa l'app da sola, vedi
[Errori delle centraline](diagnosi.md). Multiecuscan serve per tutto il resto.

L'interfaccia risponde come un ELM327 v1.4: funziona anche con **AlfaOBD**.

> **DA COMPLETARE:** quale versione di Multiecuscan serve (gratuita o registrata) per la Giulia e per le funzioni
> descritte qui, e con quale versione l'ho provata.

---

## Come funziona

- A modalità spenta la porta USB della C1 è **muta**: collegata a un PC, la scheda non si presenta come interfaccia.
- Quando la attivi, la C1 accende la porta USB e il PC vede una nuova **porta seriale (COM)**. Il dispositivo si chiama
  **"Ludem Alfa Can Link"** (produttore "Ludem").
- Quando il PC ha aperto la porta, la C1 **si fa da parte**: smette di fare il suo lavoro normale e passa al PC tutto
  quello che serve.
- Ogni richiesta di Multiecuscan parte prima sulla linea dove la centralina è già stata trovata. Se la centralina è
  nuova, la C1 prova le linee una dopo l'altra (al massimo 200 ms per tentativo) e si ricorda quella giusta (fino a 16
  centraline, finché la C1 non si riavvia).
- Le richieste per le linee C2 e BH passano sulla seriale tra le schede: quelle centraline rispondono un po' più
  lentamente di quelle della linea C1.
- Se in una risposta lunga si perde un pezzo (sequenza sbagliata), il programma riceve `<RX ERROR`, non "NO DATA": la
  centralina resta sulla linea dove ha risposto.
- Ogni volta che il programma sul PC apre o chiude la porta, la C1 scarta i dati e il comando a metà della
  connessione precedente: una nuova connessione parte pulita.

| Linea | Pin della presa OBD | Velocità | Ordine dei tentativi |
|---|---|---|---|
| **C1** | 6 / 14 | 500 kbit/s | prima, di solito |
| **C2** | 12 / 13 | 500 kbit/s | seconda |
| **BH** | 3 / 11 | 125 kbit/s | terza; prima se Multiecuscan chiede una velocità diversa da 500 kbit/s |

> [!IMPORTANT]
> Per raggiungere le linee C2 e BH anche **C2 e BH devono avere il firmware di Ludem Alfa Can**: contiene la parte
> che fa da ponte. Con il firmware BACCAble originale su C2 e BH, Multiecuscan raggiunge solo le centraline della
> linea C1. Aggiornarle è semplice: [Firmware delle schede](firmware-schede.md).

---

## Cosa serve

| Cosa | Note |
|---|---|
| **Portatile con Multiecuscan** | Usalo **a batteria, non collegato alla presa di casa**: il caricatore attaccato alla rete metterebbe in comune la massa di casa con quella dell'auto ([guida 2.5](../guida/02-collegamenti.md#25-alimentazione)). |
| **Cavo USB-C** | Dal portatile alla presa USB-C della scheda C1. Porta sia l'alimentazione sia i dati. |
| **App collegata all'auto** | Il Ludem Link deve essere acceso e collegato al telefono. |
| **Ludem Link alimentato dall'auto** | Porta la massa comune alla scheda C1 (filo dedicato verso l'ESP32): non staccarlo. |
| **C2 e BH col firmware di Ludem Alfa Can** | Solo per raggiungere le centraline delle linee C2 e BH. |
| **Mantenitore di carica** | Per le sessioni lunghe: il quadro resta acceso a motore spento. |

### Impostazioni in Multiecuscan

| Voce | Cosa scegliere |
|---|---|
| **Interfaccia** | **ELM327** (nelle impostazioni di Multiecuscan, sezione dell'interfaccia). |
| **Porta** | La porta COM comparsa dopo l'attivazione. Su Windows la trovi in Gestione dispositivi → Porte (COM e LPT); nelle proprietà, la "descrizione dispositivo segnalata dal bus" è "Ludem Alfa Can Link". |
| **Velocità** | Indifferente: la porta è virtuale, la C1 ignora la velocità impostata. |
| **Protocollo e linea** | Non c'è niente da scegliere: la velocità del bus la chiede Multiecuscan e la C1 sceglie la linea da sola. |

La scheda si presenta come una normale porta seriale USB (classe CDC, identificativo USB `0483:5740`).

> **DA COMPLETARE:** nomi esatti delle voci nel menu delle impostazioni di Multiecuscan (con uno screenshot), ed
> eventuale driver da installare sulle versioni di Windows più vecchie della 10.

---

## Passo per passo

Apri **Auto** (la home) → sezione **Officina** → **Multiecuscan**. Il sottotitolo della riga dice lo stato:
"Diagnosi e configurazione dal PC" (spenta), "In attesa del PC", "Attiva".

In alto c'è la barra "N di 6". La **✕** chiude la procedura in qualsiasi momento. Se l'interfaccia è ancora **accesa**
(in attesa del PC o attiva), prima di uscire l'app chiede **"Spegnere l'interfaccia?"**: finché resta accesa le
funzioni dell'auto sono sospese. **Spegni** la spegne e ti porta al passo 6, per rimettere la spina
dell'alimentazione; **Annulla** ti lascia nella procedura. Lo stesso vale per **Indietro** dal primo e dall'ultimo
passo.

Se riapri la procedura con l'interfaccia accesa riparti dal punto giusto: dal passo **4** se è in attesa del PC, dal
passo **5** se è attiva.

### 1. Multiecuscan

![Primo passo della procedura Multiecuscan](../img/officina.webp)

Ti ricorda cosa ti serve (portatile con Multiecuscan e cavo USB-C), che durante la sessione le funzioni dell'auto
sono sospese e che **prima di modificare configurazioni** devi salvare un backup con Multiecuscan.

Tocca **Inizia**.

### 2. Prima di cominciare

![Prima di cominciare: i tre controlli](../img/mes-check.webp)

"Auto ferma, quadro acceso, motore spento. Per sessioni lunghe tieni la batteria sotto carica."

L'app controlla da sola tre cose:

- **App collegata all'auto**
- **Auto ferma**
- **Motore spento**

**Avanti** si accende solo quando sono tutte e tre a posto.

### 3. Collega il PC alla scheda C1

![Collega il PC alla scheda C1](../img/mes-pc.webp)

1. Accendi il portatile.
2. Stacca dalla scheda C1 la spina del cavo di alimentazione (quella del cavo a Y).
3. Al suo posto collega il cavo USB-C che va al portatile.

La C1 si spegne un istante e si riaccende **alimentata dal PC**. Aspetta che l'app la veda tornare:

- **Scheda C1 riavviata**
- **Di nuovo in comunicazione**

Poi **Avanti**. Se lo scambio è stato così veloce che l'app non ha visto la scheda spegnersi, c'è il pulsante di
riserva **Il C1 non si è spento? Avanti lo stesso**.

Perché in quest'ordine: sulle schede UCAN la presa USB-C porta sia la corrente sia i dati, quindi il cavo del PC
prende il posto di quello di alimentazione e la C1 si riavvia. Se attivassi l'interfaccia prima, il riavvio la
spegnerebbe. C2 e BH restano alimentate come sempre.

### 4. Attiva l'interfaccia

![Interfaccia accesa, in attesa del PC](../img/mes-attesa.webp)

Tocca **Attiva**. La C1 accende la porta USB e sul PC compare una nuova porta COM.

- Mentre aspetta il PC: "Interfaccia accesa, in attesa del PC (al massimo 60 secondi)…"
- Quando il PC ha aperto la porta: "Il PC è collegato: sul computer c'è una nuova porta COM."

Controlli: **Interfaccia accesa**, **PC collegato**. Poi **Avanti**.

Se il PC non si collega entro **60 secondi** l'interfaccia si spegne da sola: compare "Multiecuscan: nessun PC
collegato" e la schermata [Sessione chiusa dalla scheda C1](#sessione-chiusa-dalla-scheda-c1). Controlla il cavo e
tocca **Riattiva l'interfaccia**.

### 5. Usa Multiecuscan

![Sessione Multiecuscan attiva](../img/mes-attiva.webp)

1. Apri Multiecuscan sul PC.
2. Nelle impostazioni scegli l'interfaccia **ELM327** sulla porta COM appena comparsa.
3. Collegati: raggiungi le centraline di tutte e tre le linee.

Controllo: **Interfaccia attiva**. Quando hai finito tocca **Ho finito**.

### 6. Chiudi la sessione

1. Chiudi Multiecuscan sul PC.
2. Tocca **Disattiva**: l'auto riprende le sue funzioni.
3. Stacca il cavo del PC dalla scheda C1 e rimetti la spina dell'alimentazione: la scheda si riavvia sullo
   step-down.

Controlli:

- **Interfaccia spenta**
- **Alimentazione rimessa (scheda riavviata)**
- **Auto di nuovo in comunicazione**

Quando sono a posto il pulsante diventa **Fine**. Se l'app non riesce a vedere il riavvio della scheda, a interfaccia
spenta c'è il pulsante di riserva **Fine senza controllo**.

### 7. Sessione chiusa

"La scheda C1 è di nuovo alimentata dall'auto e tutte le funzioni sono ripartite." Tocca **Fine**.

---

## Durante la sessione

Finché aspetta il PC la C1 lavora normalmente. Da quando il PC apre la porta:

| Cosa | Durante la sessione |
|---|---|
| **Scheda C1** | Niente richieste sue alle centraline (parametri), niente messaggi normali verso C2 e BH, niente sonno profondo. |
| **Schede C2 e BH** | Fanno solo da ponte per Multiecuscan: le loro funzioni normali sono ferme. |
| **App** | Resta collegata e vede lo stato della sessione, ma i valori dell'auto non si aggiornano. |
| **Comandi, impostazioni, lettura errori** | Rifiutati con il messaggio **"Non disponibile con Multiecuscan attivo"**. L'unico comando accettato è quello che spegne l'interfaccia. |
| **Immobilizzatore della C1** | Non interviene: durante la sessione la C1 non guarda il traffico sul bus. |

Sull'immobilizzatore: con un'interfaccia esterna attaccata alla presa OBD, a motore spento, va spento prima
([guida 3.1](../guida/03-firmware-schede.md#immobilizzatore-di-baccable-acceso-di-fabbrica)). Con Multiecuscan
passato dalla C1 non serve.

---

## Come si chiude

| Come | Quando | Messaggio nell'app |
|---|---|---|
| **Disattiva** nell'app (passo 6) | subito | "Multiecuscan disattivato" |
| PC scollegato | il collegamento USB col PC si interrompe per più di **5 secondi** (per esempio portatile in sospensione) | "Multiecuscan: PC scollegato" |
| Nessun comando dal PC | dopo **10 minuti** senza comandi | "Multiecuscan chiuso: 10 minuti senza comandi" |
| Il PC non arriva | entro **60 secondi** dall'attivazione | "Multiecuscan: nessun PC collegato" |

Chiudere Multiecuscan sul PC non spegne l'interfaccia: resta attiva finché non succede una di queste quattro cose
(senza comandi, dopo 10 minuti). Se stacchi il cavo del PC, la C1 resta senza corrente (era alimentata dal PC) e
ripartirà normale appena rimetti la sua spina.

Il messaggio compare in basso sul telefono e come avviso in Android Auto. In ogni caso:

- la porta USB della C1 si spegne (il PC vede sparire la porta COM);
- il ponte si spegne su tutte e tre le schede;
- la C1 riprende il suo lavoro e rimanda a C2 e BH lo stato delle funzioni;
- i tempi del sonno profondo ripartono da quel momento, così le schede non si addormentano subito.

### Sessione chiusa dalla scheda C1

Se la sessione si chiude da sola mentre sei al passo 4 o 5, la procedura mostra **Sessione chiusa dalla scheda C1**
con il motivo:

- "Il PC si è scollegato (porta USB chiusa da più di 5 secondi)."
- "Per 10 minuti non sono arrivati comandi dal PC."
- "Il PC non si è collegato entro 60 secondi dall'attivazione."
- "L'interfaccia si è spenta." (se l'app la vede spenta senza averne ricevuto il motivo)

"La scheda C1 ha ripreso le sue funzioni." Due scelte:

- **Riattiva l'interfaccia**: torni al passo 4 per riprendere a lavorare;
- **Chiudi la sessione**: vai al passo 6, per rimettere la spina dell'alimentazione sulla C1.

---

## Avvertenze

> [!WARNING]
> Una configurazione sbagliata può spegnere funzioni dell'auto o accendere spie. **Prima di modificare qualsiasi
> configurazione salva un backup con Multiecuscan**, e cambia solo ciò che conosci.

- **Auto ferma, motore spento, quadro acceso**: la procedura non va avanti altrimenti.
- **Batteria**: a quadro acceso e motore spento la batteria si scarica. Per le sessioni lunghe usa un mantenitore di
  carica.
- **Portatile a batteria**, non collegato alla rete elettrica.
- **Non staccare il Ludem Link** durante la sessione: porta la massa comune alla C1.
- **Pause lunghe**: dopo 10 minuti senza comandi dal PC l'interfaccia si chiude da sola. Se succede, riattivala
  dall'app.
- **Risposte molto lunghe**: la C1 ricompone risposte delle centraline fino a **2048 byte**. Una risposta più lunga
  viene ricevuta fino in fondo ma al programma arriva `BUFFER FULL`, mai una risposta tagliata.

---

## Problemi frequenti

| Problema | Cosa fare |
|---|---|
| Al passo 2 **Avanti** resta grigio | Controlla quale spunta manca: app non collegata, auto non ferma o motore acceso. |
| Al passo 3 non si spunta "Scheda C1 riavviata" | Lo scambio dei cavi è stato troppo veloce: se l'app è "Di nuovo in comunicazione", usa **Il C1 non si è spento? Avanti lo stesso**. |
| Al passo 3 l'app non torna "in comunicazione" | Il portatile è spento o in sospensione (la C1 prende corrente dal PC), oppure il cavo è solo di ricarica. |
| Sul PC non compare nessuna porta COM | Hai attivato prima di collegare il cavo, o il PC non è arrivato entro 60 s: tocca di nuovo **Attiva**. Prova un altro cavo USB-C (deve portare i dati). |
| "Multiecuscan: nessun PC collegato" | Il PC non ha aperto la porta entro 60 s. Controlla il cavo e riattiva. |
| "Multiecuscan: PC scollegato" | Cavo staccato, portatile in sospensione o porta USB del PC spenta per risparmio energetico. |
| "Multiecuscan chiuso: 10 minuti senza comandi" | Multiecuscan è rimasto fermo troppo a lungo. Riattiva dall'app. |
| "Non disponibile con Multiecuscan attivo" | Hai usato un comando o un'impostazione durante la sessione. Chiudi prima la sessione (passo 6). |
| Multiecuscan non trova le centraline di C2 o BH | C2 e BH hanno ancora il firmware BACCAble originale: [aggiornale dal telefono](firmware-schede.md). |
| Multiecuscan non risponde affatto | Controlla di aver scelto **ELM327** e la porta COM giusta (quella "Ludem Alfa Can Link"). |
| Dopo la sessione l'app non riceve più dati | Hai rimesso la spina dell'alimentazione sulla C1? La scheda deve riavviarsi sullo step-down. |
