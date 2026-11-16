# Firmware delle schede dal telefono

Aggiorni il firmware delle schede **C1**, **C2** e **BH** direttamente dal telefono, con un **cavo OTG**: niente PC,
niente programmi da installare, niente conversioni di file. Scegli la scheda e il file `.elf`, tieni premuto **BOOT**
mentre la colleghi, tocchi **Scrivi il firmware**. L'app cancella solo lo spazio del programma, scrive, **rilegge
tutto per verificare** e fa ripartire la scheda. Impostazioni e statistiche restano dove sono.

<p align="center">
  <img src="../img/firmware.webp" width="30%" alt="Scelta della scheda">
  <img src="../img/firmware-file.webp" width="30%" alt="File scelto e controlli">
  <img src="../img/firmware-dfu.webp" width="30%" alt="Scheda in DFU e permesso USB">
</p>
<p align="center"><em>La scelta della scheda, il file controllato e la scheda in DFU.</em></p>

---

## Perché serve

- Per installare una **nuova versione** delle schede, appena esce nella pagina Releases.
- Per mettere su **C2 e BH** il firmware di Ludem Alfa Can: senza, [Multiecuscan](multiecuscan.md) raggiunge solo la
  linea C1.

Puoi farlo in garage, accanto all'auto: la funzione va **anche senza Ludem Link e senza PIN**.

---

## Cosa serve

| Cosa | Note |
|---|---|
| **Telefono con l'app** | Il telefono deve fare da "host" USB (OTG): quasi tutti i telefoni recenti lo fanno. |
| **Cavo o adattatore OTG** | Dal telefono alla presa **USB-C della scheda**. Deve portare i dati, non solo la corrente. |
| **Il file `.elf` della scheda** | Dalla pagina **Releases** (`ludem-alfa-can-C1-<versione>.elf`, `-C2-`, `-BH-`). Copialo sul telefono, per esempio in **Download**. |
| **Accesso alla scheda** | La sua spina USB-C e il tasto **BOOT**. La morsettiera CAN può restare collegata. |

Le schede devono essere STM32F072**CB** (128 KB), come le FYSETC UCAN V1.0 della [guida](../guida/01-hardware.md).

---

## Passo per passo

Apri **Auto** (la home) → sezione **Officina** → **Firmware schede** ("C1, C2 o BH col cavo OTG"). In alto c'è la
barra "N di 3".

### 1. Scegli la scheda e il file

![Scelta della scheda](../img/firmware.webp)

Titolo **Aggiorna firmware**.

1. Tocca **C1**, **C2** o **BH**. Sotto compare il ruolo della scheda:
   - "Scheda C1: linea motore, collegata al Ludem Link"
   - "Scheda C2: linea ESC/TC, Dyno"
   - "Scheda BH: linea quadro, specchietti"
2. Tocca **Scegli il file .elf** (poi **Cambia file**) e prendi il file.

![File scelto e controlli](../img/firmware-file.webp)

L'app legge il file e mostra il nome, la dimensione e lo spazio che occupa (per esempio "64,1 KB ·
0x08000000–0x0801006C"). Nei firmware dalla 0.4.2 legge anche la scheda e la versione scritte **dentro il file** e le
mostra: "Firmware C1 · Ludem 0.4.2 (BACCAble 3.2.4)". Poi lo controlla:

| Controllo | Se non va |
|---|---|
| È un file ELF per ARM a 32 bit | "Non è un file ELF", "ELF non per ARM", "ELF troncato", "Nessun dato da scrivere nell'ELF"… (rifiutato) |
| Parte dall'inizio della flash (`0x08000000`) | "Il firmware non parte dalla flash" (rifiutato) |
| Non supera lo spazio del programma della scheda | "Troppo grande per la C1: arriva a 0x…, il limite è 0x0801E000" (rifiutato) |
| Il **contenuto** è per la scheda scelta | "Il firmware è per la C2, non per la C1" (rifiutato, anche se il file è stato rinominato) |
| Il nome concorda col contenuto | "Il nome dice C2, ma il contenuto è per la C1" (**avviso**: vale il contenuto) |

### Il controllo del contenuto

Ogni firmware delle schede dalla **0.4.2** contiene un marcatore con la sua sigla e la sua versione
(`LUDEM-BOARD=C1 Ludem 0.4.2 (BACCAble 3.2.4)`). L'app lo cerca nei dati che sta per scrivere: se dice un'altra
scheda, il file è rifiutato qualunque nome abbia.

I firmware **senza marcatore** (versioni precedenti o compilati da altri sorgenti) passano con un avviso, e per loro
resta il controllo sul **nome**:

| Nome del file | Esito |
|---|---|
| Sigla di un'altra scheda | "Il nome dice C2, non C1" (rifiutato) |
| Sigla giusta | "Il file non contiene il marcatore della scheda (firmware precedente o diverso): controlla che sia per la C1" (**avviso**) |
| Nessuna sigla | "Il file non indica la scheda né nel contenuto né nel nome: controlla che sia per la C1" (**avviso**) |

La sigla conta solo come **parola a sé**, separata da trattini, punti, spazi o altri segni, maiuscola o minuscola:
`ludem-alfa-can-C1-0.4.2.elf` e `c1.elf` dicono C1, `C1baccable.elf` no.

Limiti di spazio:

| Scheda | Il programma può arrivare fino a | Spazio |
|---|---|---|
| **C1** | `0x0801E000` | 120 KB |
| **C2** | `0x08010000` | 64 KB |
| **BH** | `0x08010000` | 64 KB |

Con un file valido compare la spunta **File valido** e **Avanti** si accende. Il file resta **ricordato per ogni
scheda**: la volta dopo basta scegliere la scheda e confermare.

### 2. Collega la scheda in DFU

![Scheda in DFU e permesso USB](../img/firmware-dfu.webp)

Titolo **Collega la scheda C1 in DFU** (o C2, BH).

1. Stacca la spina USB-C della scheda C1 (o C2, BH) dal cavo a Y.
2. Tieni premuto il tasto **BOOT** della scheda.
3. Collegala al telefono col cavo OTG, poi rilascia BOOT.
4. Consenti l'accesso USB quando il telefono lo chiede.

L'app cerca la scheda ogni secondo circa. Controlli:

- **Scheda in DFU trovata** — il telefono vede il bootloader della scheda (dispositivo USB `0483:DF11`);
- **Accesso USB consentito** — tocca **Consenti accesso USB** e conferma nella finestra di Android.

Sotto c'è il riepilogo, per esempio "C1 ← ludem-alfa-can-C1-0.4.2.elf". Quando tutto è a posto il pulsante diventa
**Scrivi il firmware**.

> [!IMPORTANT]
> Finché la **C1** è staccata il Ludem Link non riceve dati dall'auto. Dopo il flash, rimontata la scheda, controlla
> che l'app si ricolleghi e che **l'auto acceleri**. Tieni a portata di mano il
> [codice di sblocco dal volante](pedale-e-luci.md#codice-di-sblocco-dal-volante).

### 3. Scrittura

"Scrittura in corso" — "Non staccare la scheda e non chiudere l'app."

| Fase | Cosa fa |
|---|---|
| **Cancellazione** | Cancella solo le pagine da 2 KB occupate dal nuovo firmware. |
| **Scrittura** | Scrive il firmware a blocchi (della dimensione che chiede il bootloader, di solito 2 KB). |
| **Verifica** | Rilegge tutto e lo confronta byte per byte con il file. |
| **Avvio** | Fa ripartire la scheda col firmware nuovo. |

Vedi la fase, "N di M" e una barra unica. Durante la scrittura lo schermo resta acceso e **Indietro** e **✕** non
funzionano: la scrittura non si può interrompere dall'app. Se il bootloader rifiuta un comando di cancellazione,
l'app lo ripete da sola fino a 3 volte.

### 4. Firmware aggiornato

"ludem-alfa-can-C1-0.4.2.elf scritto e verificato sulla C1: la scheda è ripartita col firmware nuovo. Staccala dal
telefono e rimontala in auto." Per la C1 aggiunge: "Poi controlla che l'app si ricolleghi e che l'auto acceleri."

Per la **C1** con un firmware dalla 0.4.2 la pagina mostra anche la versione scritta e quella che la scheda manda
all'app quando torna in comunicazione:

- "Scritto: Ludem 0.4.2 (BACCAble 3.2.4)"
- "Letto dalla C1: in attesa del collegamento", poi la versione letta.

Rimontata la C1, con il Ludem Link collegato, si spunta **La C1 risponde con la versione scritta**.

- **Fine** chiude.
- **Aggiorna un'altra scheda** torna al passo 1.

Ogni scrittura finisce anche nel **Registro eventi** (Officina → Registro eventi): "Firmware C1: scrittura di …",
"scritto e verificato", oppure "ERRORE: …" con il motivo.

---

## Cosa NON viene cancellato

L'app cancella **solo le pagine del nuovo firmware**, dall'inizio della flash fino alla fine del file. Il resto della
memoria non viene toccato:

| Scheda | Zona | Cosa contiene |
|---|---|---|
| **C1** | `0x08000000` – `0x0801DFFF` | Il programma (al massimo 120 KB; oggi ne usa circa 64). |
| **C1** | `0x0801E000` – `0x0801EFFF` | Riservata. |
| **C1** | `0x0801F000` – `0x0801F7FF` | **Statistiche** (tempi 0-100 e 100-200). |
| **C1** | `0x0801F800` – `0x0801FFFF` | **Impostazioni**: tutte quelle dell'app, l'immobilizzatore, il codice di sblocco dal volante. |
| **C2**, **BH** | `0x08000000` – `0x0800FFFF` | Il programma (al massimo 64 KB). |
| **BH** | `0x0801F800` – `0x0801FFFF` | I dati che la BH salva. |

Dopo l'aggiornamento della C1 ritrovi le impostazioni come le avevi lasciate.

---

## Ordine consigliato

Per aggiornare tutte e tre le schede:

1. **BH**
2. **C2**
3. **C1**, per ultima.

Usa i **tre file della stessa release**. Facendo la C1 per ultima, mentre aggiorni le altre due il Ludem Link continua
a ricevere dati, e alla fine fai una sola prova completa in auto: app collegata, auto che accelera, funzioni delle
tre linee ([guida, capitolo 6](../guida/06-primo-avvio.md)).

La versione del firmware della C1 la vedi in **Sistema → Modulo C1 → Firmware della scheda C1** ("Ludem 0.4.2 · base
BACCAble 3.2.4"; [telefono → Sistema](telefono.md#sistema)). Quelle di C2 e BH l'app non le legge.

> **DA COMPLETARE:** l'app non avvisa se app, Ludem Link e schede sono di versioni diverse. Finché non c'è un
> controllo, tieni tutto alla stessa release.

---

## Tempi

> **DA COMPLETARE:** durata misurata di una scrittura completa per la C1 (circa 64 KB) e per C2/BH.

---

## Se qualcosa va storto

Se la scrittura non riesce compare **Scrittura non riuscita**, con il motivo e "La scheda è ancora nel bootloader: il
firmware si può riscrivere. Ricollegala in DFU e riprova." Tocca **Riprova**: torni al passo 2.

Il bootloader DFU è nella memoria di sola lettura dello STM32: **non si cancella**. Anche se la scrittura si
interrompe a metà (cavo staccato, app chiusa, telefono spento), tenendo premuto BOOT mentre colleghi la scheda torni
sempre al bootloader e puoi riscrivere il firmware.

| Problema | Cosa fare |
|---|---|
| "Scheda in DFU trovata" non si spunta | Ricollega tenendo premuto **BOOT** finché il cavo non è inserito. Prova un altro cavo OTG (deve portare i dati). Controlla che il telefono supporti l'OTG. |
| "Accesso USB consentito" non si spunta | Tocca di nuovo **Consenti accesso USB** e accetta nella finestra di Android. |
| "Interfaccia DFU occupata" | Un'altra app sta usando la scheda: chiudila, stacca e ricollega in DFU. |
| "Verifica fallita a 0x…" | Quello che c'è nella scheda non corrisponde al file. **Riprova**; se si ripete, cambia cavo. |
| "Il bootloader non risponde durante …" / "Scrittura USB fallita durante …" | Contatto incerto o cavo lungo: **Riprova**, meglio con un cavo corto. |
| "Il firmware è per la …, non per la …" / "Il firmware non parte dalla flash" / "Troppo grande per la …" | Il file non è un firmware per questa scheda: prendi quello giusto dalle Releases. |
| Dopo il flash della C1 l'app non si ricollega | Controlla di aver rimesso la spina USB-C della C1 nel cavo a Y. Se hai scritto il file di un'altra scheda, rifai il flash col file della C1. |
| Dopo il flash della C1 l'auto non accelera | Sblocca il pedale dal telefono o col [codice dal volante](pedale-e-luci.md#codice-di-sblocco-dal-volante), poi controlla il collegamento C1 ↔ Ludem Link ([guida 6.10](../guida/06-primo-avvio.md#610-se-qualcosa-non-va)). |

> [!WARNING]
> Il controllo del contenuto vale per i firmware **dalla 0.4.2**. Per quelli più vecchi l'app guarda solo il **nome**
> e la **dimensione**: un firmware di C2 o BH senza marcatore, rinominato con "C1", entra nello spazio della C1. Con
> quei file tieni la sigla giusta nel nome.

---

## Dal PC, se preferisci

Puoi scrivere le schede anche dal PC con **dfu-util** e i file `.bin` delle Releases:
[guida 3.5](../guida/03-firmware-schede.md#35-flash-dal-pc-con-dfu-util). Come mettere una scheda in DFU:
[guida 3.3](../guida/03-firmware-schede.md#33-mettere-una-scheda-in-dfu).
