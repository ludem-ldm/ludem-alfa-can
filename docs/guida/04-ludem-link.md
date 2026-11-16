# 4. Ludem Link (ESP32)

**Cosa serve per questo capitolo**

- La NodeMCU ESP-32S e un cavo **micro-USB dati** (non solo ricarica).
- Su Windows e macOS il driver del convertitore USB **CP2102** (Silicon Labs), se il sistema non vede la porta.
- I file del Ludem Link della pagina **Releases** e **esptool** (`pip install esptool`), punto 4.3.
- Un monitor seriale a **115200 baud** (per esempio `python -m serial.tools.miniterm`, che arriva insieme a esptool, PuTTY o il monitor seriale
  dell'IDE Arduino).
- Se le hai: l'indirizzo **MAC** delle luci ZNOOZ Symphony.

Se il caricamento resta fermo su `Connecting...`, tieni premuto il tasto **BOOT** della NodeMCU finché non parte la
scrittura.

Per riconoscere la versione installata guarda la prima riga che il Ludem Link scrive sulla seriale all'avvio, per
esempio `=== Ludem Link 0.4.1 — PhoneLink + ZNOOZ + Pedal Sprint ===`.

---

## 4.1 Cosa fa il Ludem Link

- Ponte tra la scheda **C1** (seriale a 38400 baud su GPIO4/GPIO5) e l'app (Bluetooth LE, protetto da **PIN**).
- Legge in ascolto il bus CAN C1 (SN65HVD230 su GPIO16/GPIO17, 500 kbit/s), solo per la modalità DNA.
- Colora le **luci ZNOOZ Symphony** secondo la modalità DNA.
- Comanda il **modulo pedale** (Pedal Sprint UV): mappa per modalità DNA, blocco dell'acceleratore ad auto spenta.
- Va in sonno profondo quando l'auto dorme (capitolo 2.5).

Il controller Bluetooth gestisce **3 collegamenti** contemporanei: telefono, luci e modulo pedale.

Pin usati:

| Pin | Uso |
|---|---|
| GPIO4 | RX dalla C1 (anche risveglio dal sonno) |
| GPIO5 | TX verso la C1 (open-drain), unito a GPIO4 |
| GPIO16 | RX del CAN (modulo SN65HVD230) |
| GPIO17 | TX del CAN (modulo SN65HVD230) |
| GPIO2 | LED: lampeggio lento (1 s) = luci ZNOOZ collegate; veloce (0,2 s) = luci non collegate (o non impostate) |

I collegamenti fisici sono nello [schema dei collegamenti](02-collegamenti.md#lo-schema-completo) (capitolo 2).

---

## 4.2 MAC delle luci ZNOOZ

Il MAC delle luci si imposta dalla seriale dopo il caricamento del firmware (comandi del punto 4.5) e resta salvato
nell'ESP32.

```
SET Z MAC aa:bb:cc:dd:ee:ff
```

Il Ludem Link si scollega dalle luci precedenti e cerca quelle nuove. Se si collegano, il MAC è giusto: `GET STATUS`
mostra `ZNOOZ=OK` e il LED della NodeMCU lampeggia lento (una volta al secondo) invece che veloce. Per provare un indirizzo **senza salvarlo** (fino al riavvio) c'è `TEST MAC Z aa:bb:cc:dd:ee:ff`.

**Come trovare il MAC delle luci.** Usa un'app gratuita che legge i dispositivi Bluetooth vicini, per esempio
**nRF Connect** (Android e iPhone):

1. Accendi le luci e chiudi l'app ufficiale delle luci sul telefono (le luci accettano un collegamento alla volta).
2. In nRF Connect avvia la scansione vicino all'auto: compare un elenco di dispositivi, ognuno con il suo MAC.
3. Per essere sicuro di quale sia, toccalo e collegati: le luci hanno il servizio **`FFF0`** con la caratteristica
   **`FFF3`**. Il MAC è scritto sotto il nome, nel formato `AA:BB:CC:DD:EE:FF`.
4. Scollegati da nRF Connect e scrivi sul Ludem Link `SET Z MAC aa:bb:cc:dd:ee:ff`.

**Se non hai le luci ZNOOZ** non devi fare niente: finché non imposti un MAC il Ludem Link non le cerca e il
Bluetooth resta libero per telefono e modulo pedale. Per togliere luci impostate prima: `FORGET Z`.

## 4.3 Caricare il firmware

Nella pagina **Releases** del repository ci sono due file del Ludem Link:

| File | Quando usarlo |
|---|---|
| `ludem-link-<versione>-completo.bin` | **prima installazione** su una NodeMCU nuova: contiene tutto (avvio, partizioni, programma) |
| `ludem-link-<versione>-app.bin` | **aggiornamenti**: solo il programma, lascia intatti PIN, modulo pedale abbinato, MAC delle luci e impostazioni |

Serve **esptool** (`pip install esptool`). Collega la NodeMCU al PC e trova la sua porta (Linux `/dev/ttyUSB0`,
Windows `COMx`, macOS `/dev/cu.usbserial-…`). Nei comandi `<versione>` è la versione del rilascio, per esempio
`0.4.1`.

Prima installazione:

```bash
python -m esptool --chip esp32 --port <porta> --baud 115200 write_flash 0x0 ludem-link-<versione>-completo.bin
```

Aggiornamento:

```bash
python -m esptool --chip esp32 --port <porta> --baud 115200 write_flash 0x10000 ludem-link-<versione>-app.bin
```

Dopo la prima installazione **non riscrivere il `-completo.bin`**: cancella PIN e abbinamenti (telefono, modulo
pedale, luci) e le impostazioni. Per gli aggiornamenti usa il `-app.bin` a `0x10000`. Dopo la prima installazione vai
al punto 4.4 per leggere il PIN.

Note:

- Se la scrittura si blocca o fallisce, tieni `--baud 115200`: con velocità più alte il convertitore USB (CP2102)
  della NodeMCU può piantarsi.
- **Non cancellare tutta la flash** (niente "Erase All Flash" né immagini "merged" scritte da 0, compreso il
  `-completo.bin` delle Releases): nella memoria NVS ci sono il PIN, il modulo pedale abbinato e le impostazioni di
  luci e pedale. Il `-app.bin` a `0x10000` li lascia intatti.

> **Attenzione al pedale.** Dopo un riavvio (flash, apertura della seriale, mancanza di corrente) il Ludem Link
> riparte con **l'acceleratore bloccato** finché il telefono abbinato non si ricollega. Fai flash e prove **ad auto
> ferma** e tieni il telefono a portata. Vedi anche il punto 4.7.

---

## 4.4 Primo avvio: leggere il PIN

Al primo avvio il Ludem Link genera un **PIN casuale a 6 cifre** e lo salva. Lo scrive sulla seriale.

> **Al banco, senza la C1 e senza il bus CAN**, il Ludem Link va in sonno profondo dopo 2 minuti e la seriale
> smette di rispondere. Appena apri il monitor scrivi `NOSLEEP` (vale fino al riavvio), oppure premi il tasto **EN**
> della NodeMCU per riavviarla.

1. Apri il monitor seriale a **115200 baud**:

   ```bash
   python -m serial.tools.miniterm <porta> 115200
   ```

2. Cerca la riga:

   ```
   [BLE] PIN app: nnnnnn (SET PIN nnnnnn per cambiarlo)
   ```

3. Annota il PIN: servirà al telefono per l'abbinamento (capitolo 5).

Il PIN viene stampato a ogni avvio. Aprire la seriale può riavviare l'ESP32 (segnali DTR/RTS): in auto fallo solo ad
auto ferma.

### Cambiare il PIN

```
SET PIN 123456
```

Il PIN deve avere esattamente 6 cifre. Poi riavvia il Ludem Link e, sul telefono, **rimuovi il vecchio abbinamento** di "Ludem Link" prima di rifarlo col PIN
nuovo.

---

## 4.5 Abbinamento del modulo pedale

> **Prima installazione col modulo pedale: leggi prima di collegare all'auto.** Appena il Ludem Link aggancia il
> modulo pedale (a motore spento), **l'acceleratore viene bloccato** e resta bloccato finché non colleghi il telefono
> abbinato col PIN. Il codice di sblocco dal volante non c'è ancora: lo crea l'app al primo collegamento. Fai il
> primo avvio con l'app **già installata**, ad **auto ferma**, **abbina subito il telefono** (capitolo 5.3) e
> **annota il codice** (Funzioni → Pedale → Codice di sblocco dal volante).

Non serve configurare niente: al primo avvio il Ludem Link **si abbina da solo al primo modulo pedale** che trova
(nome Bluetooth che inizia con `UV__`) e da quel momento si collega **solo a quello**.

1. Accendi il modulo pedale (auto aperta).
2. Assicurati che il modulo **non sia collegato ad altre app**: accetta un solo collegamento Bluetooth alla volta.
3. Sulla seriale vedrai:

   ```
   [NVS] Modulo pedale: nessuno (si abbina il primo UV__)
   [PS] Cerco un modulo da abbinare...
   ```

   La ricerca dura 5 s e si ripete ogni 30 s finché non trova un modulo.
4. Controlla con `GET PS` che il modulo risulti collegato (`PS=OK`).

Comandi per l'abbinamento:

| Comando | Effetto |
|---|---|
| `GET PS` | stato del modulo pedale (collegato, mappa, `on`, `block`, versione) |
| `SET PS MAC aa:bb:cc:dd:ee:ff` | si collega solo al modulo con questo MAC |
| `FORGET PS` | dimentica il modulo: al prossimo giro si abbina il primo `UV__` trovato |

---

## 4.6 Comandi seriali utili

Si scrivono nel monitor seriale (115200 baud), una riga per comando, con invio a capo.

| Comando | A cosa serve |
|---|---|
| `GET STATUS` | stato generale: luci (`ZNOOZ=OK`), modulo pedale (`PS=OK`), mappa, collegamento con la C1 (`C1=OK`), app collegate (`app=`) |
| `GET LINE` | diagnosi del filo verso la C1: livelli di GPIO4/GPIO5 e byte ricevuti (capitolo 6.2) |
| `GET PS` | stato del modulo pedale |
| `GET CONFIG` | base del pedale, luminosità e colori delle luci per modalità DNA |
| `GET SLEEP` | ultimi sonni: durata e risveglio |
| `SET PIN nnnnnn` | cambia il PIN (poi riavvio e nuovo abbinamento del telefono) |
| `SET PS MAC <mac>` / `FORGET PS` | abbinamento del modulo pedale (punto 4.5) |
| `SET BASE <n>` | incremento di base del pedale (12..120) se il modulo non ne fornisce uno |
| `NOSLEEP` | niente sonno profondo fino al riavvio (prove al banco senza C1) |
| `SET Z MAC <mac>` / `FORGET Z` | imposta o toglie le luci ZNOOZ, salvato nell'ESP32 (punto 4.2) |
| `TEST MAC Z <mac>` | prova il MAC delle luci fino al riavvio, senza salvarlo (punto 4.2) |

Un comando sconosciuto stampa la versione e l'elenco completo dei comandi. Le righe `PS <cmd$>` e "Misura" servono
solo allo sviluppo: non usarle.

Colori e luminosità delle luci e la risposta del pedale per ogni modalità si impostano **dall'app** (capitolo 5).

---

## 4.7 Sicurezza del pedale

Il Ludem Link **blocca l'acceleratore** quando spegni il quadro ad auto ferma, e lo **sblocca** quando il tuo telefono
abbinato col PIN si ricollega.

> **È un deterrente, non un antifurto.** Il modulo pedale non chiede un abbinamento: chi conosce il sistema può
> sbloccarlo con l'app ufficiale del modulo. Il blocco ferma chi non lo conosce, ma non sostituisce un antifurto vero:
> se vuoi proteggere l'auto, monta un antifurto vero.

- Abilita l'**apertura automatica** nell'app (capitolo 5): così il telefono sblocca il pedale appena arrivi in auto.
- Se il Ludem Link non risponde, l'app prova a sbloccare il modulo pedale direttamente.
- Sblocco di riserva dal volante, senza telefono: un **codice personale** di 4–6 pressioni sui tasti della leva del
  cruise control (`+`, `−`, RES, CC on). L'app ne sceglie uno casuale al primo collegamento: lo trovi e lo cambi in
  **Funzioni → Pedale → Codice di sblocco dal volante**. Annotalo in un posto sicuro: senza telefono è il modo
  previsto per sbloccare il pedale. Il codice è salvato nella scheda C1, non è uguale per tutti.

Come funziona il codice dal volante:

- funziona solo con il **quadro acceso** e l'**auto ferma** (anche a motore spento);
- tra una pressione e l'altra al massimo **3 s**: oltre, si riparte da capo;
- contano sempre le ultime pressioni: dopo un errore basta ridigitare il codice;
- codice accettato: il quadro **lampeggia due volte** e il pedale si sblocca;
- dopo **20 tentativi sbagliati** la leva viene ignorata per **10 minuti**.

**Se non funziona niente** (telefono, codice e app): stacca il Ludem Link dall'alimentazione e riaccendi il modulo
pedale con la sua app ufficiale.

Dopo ogni flash o prova controlla con `GET PS` che il pedale risulti **sbloccato** con `on=1` e `block=0`.

---

## Licenza

Il firmware del Ludem Link è gratuito per uso personale: vedi [`LICENSE.md`](../../LICENSE.md).
