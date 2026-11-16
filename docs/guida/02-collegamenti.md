# 2. Collegamenti

**Cosa serve per questo capitolo**

- I componenti del capitolo 1.
- Saldatore, stagno, filo sottile, guaina termorestringente.
- Tester per tarare lo step-down e controllare continuità e cortocircuiti.
- Le schede **già programmate** (capitolo 3) e l'ESP32 **già programmato** (capitolo 4): conviene fare il flash al banco,
  prima di montare tutto.

---

## Lo schema completo

![Schema dei collegamenti](../img/schema-collegamenti.svg)

In sintesi:

| Da | A | Cosa passa |
|---|---|---|
| OBD 16 | step-down IN+ | +12 V permanente |
| OBD 4 / 5 | step-down IN− | massa |
| step-down OUT (5 V) | USB-C di C1, C2, BH (cavo a Y) | alimentazione delle schede |
| step-down OUT (5 V) | NodeMCU **VIN** e **GND** | alimentazione dell'ESP32 |
| OBD 6 / 14 | C1 CAN_H / CAN_L, e SN65HVD230 CAN-H / CAN-L | bus C1, 500 kbit/s |
| OBD 12 / 13 | C2 CAN_H / CAN_L | bus C2, 500 kbit/s |
| OBD 3 / 11 | BH CAN_H / CAN_L | bus BH, 125 kbit/s |
| foro **CK** di C1, C2, BH | tra loro (un filo comune) | seriale tra le schede |
| foro **DO** della C1 | NodeMCU **GPIO4 + GPIO5** (uniti) | seriale C1 ↔ Ludem Link |
| foro **G** di P2 della C1 | NodeMCU **GND** | massa dedicata |
| SN65HVD230 RX / TX / 3V3 / GND | NodeMCU GPIO16 / GPIO17 / 3V3 / GND | CAN dell'ESP32 |

I pin della NodeMCU sono indicati col numero GPIO. Sulla scheda la scritta può essere diversa: GPIO4 può comparire
come P4, IO4 o D4 (e così GPIO5); GPIO16 a volte è scritto RX2 e GPIO17 TX2.

---

## 2.1 Le tre schede sui bus CAN

Ogni scheda va su un bus CAN diverso. I bus sono disponibili sulla presa OBD dell'auto:

![Presa OBD: pin usati](../img/schema-obd.svg)

| Scheda | Ruolo | Bus | Velocità | Pin OBD CAN-H | Pin OBD CAN-L |
|---|---|---|---|---|---|
| **C1** | linea motore, collegata al Ludem Link | C1 | 500 kbit/s | **6** | **14** |
| **C2** | linea ESC/TC, Dyno | C2 | 500 kbit/s | **12** | **13** |
| **BH** | linea quadro, specchietti | BH | 125 kbit/s | **3** | **11** |

Tutte e tre le schede servono: nessuna si può togliere senza perdere funzioni.

Ogni UCAN ha una morsettiera a tre viti: **CAN_L · CAN_H · GND**.

1. Porta il CAN-H del bus sul morsetto **CAN_H** e il CAN-L sul morsetto **CAN_L**.
2. Non scambiare le schede: la C1 va sul bus C1, la C2 sul C2, la BH sul BH. Il firmware di ogni scheda è diverso.
3. **Non inserire la resistenza di terminazione da 120 Ω** sulle UCAN: i bus dell'auto sono già terminati. Lo schema
   originale di BACCAble indica la terminazione "non inserita", e sul modulo CAN dell'ESP32 la 120 Ω è stata tolta
   proprio per questo (capitolo 2.4).

> **DA COMPLETARE:** come si esclude la 120 Ω sulla FYSETC UCAN V1.0 (ponticello, interruttore o resistenza da
> togliere) e dove si trova sulla scheda; se il morsetto **GND** della morsettiera va collegato alla massa OBD o
> resta libero (nel prototipo la massa delle schede arriva dal cavo USB-C).

Sull'auto di sviluppo i tre bus sono presi direttamente dalla presa OBD e funzionano senza altri interventi. Il
README originale di BACCAble avverte che sui veicoli più recenti la presa OBD può richiedere un bypass del gateway di
sicurezza (SGW).

> **DA COMPLETARE:** da quale anno di produzione della Giulia/Stelvio serve il bypass SGW, e come si fa (oppure se
> conviene collegarsi dietro la presa, sul cablaggio).

---

## 2.2 Seriale tra le schede (C1 ↔ C2 / BH)

La C1 parla con C2 e BH su una seriale interna a un filo (38400 baud, open-drain), sul pin **PA14**, che sulla UCAN
V1.0 è il foro **CK** del connettore **P2**.

Sul retro della UCAN i sei fori di P2 sono in fila, in quest'ordine:

```
CK · DO · RES · G · B0 · 3V3
```

**CK** è a un'estremità della fila e **DO** è subito accanto. Segui sempre le scritte stampate sulla scheda. Nello
schema dei collegamenti la stessa fila è disegnata letta dall'altro capo (3V3 … CK).

1. Salda un filo sul foro **CK** di ciascuna delle tre schede.
2. Unisci i tre fili in un solo punto (un unico filo comune, come nello schema). Isola la giunzione con la guaina.
3. Non servono resistenze: i pull-up sono dentro gli STM32.
4. La massa comune tra le schede passa dal cavo a Y (i tre − sono uniti): non serve un filo di massa in più.

C2 e BH si svegliano dal sonno anche quando la C1 trasmette su questa linea.

> **DA COMPLETARE:** foto del retro delle tre UCAN con i fili su CK.

---

## 2.3 ESP32 (Ludem Link) ↔ scheda C1

Il collegamento è **un solo filo** (seriale half-duplex a 38400 baud) più la massa.

Lato C1: pin **PA13** = foro **DO** di P2 (accanto al foro CK usato per la seriale tra le schede).
Lato ESP32: **GPIO4** (RX) e **GPIO5** (TX, open-drain), uniti tra loro.

1. Sulla NodeMCU unisci i pin **GPIO4** e **GPIO5** con un ponticello (sulla scheda possono essere scritti P4/P5,
   IO4/IO5 o D4/D5).
2. Porta un filo dal ponticello GPIO4+GPIO5 al foro **DO** di P2 della **C1** (solo la C1: su C2 e BH il foro DO resta
   libero).
3. Collega la **massa** dell'ESP32 al foro **G** di P2 della **C1** (la massa della scheda) con un filo dedicato.
4. *(Facoltativo, consigliato)* Metti una resistenza da **4,7 kΩ** tra quel filo e il **3V3 dell'ESP32**.

```
NodeMCU ESP-32S                      FYSETC UCAN (C1)
GPIO4 ─┐
       ├─────────────────────────────── DO (PA13, connettore P2)
GPIO5 ─┘
    │
  [4k7 facoltativa]
    │
   3V3
   GND ──────────────────────────────── G  (massa, connettore P2)
```

Note:

- Senza la 4,7 kΩ funziona coi soli pull-up interni (prove in auto, risveglio dal sonno compreso). La resistenza
  rende la linea più robusta ai disturbi.
- La C1 usa PA13 per questa seriale: **l'SWD della C1 non è più utilizzabile**. Il firmware si aggiorna solo via USB (DFU).
- Non saldare sul pad di R20 (PB6) della UCAN: è un punto delicato, la pista si rompe facilmente. PB6 non serve.

---

## 2.4 ESP32 ↔ modulo CAN SN65HVD230

Il Ludem Link legge in sola ascolto (listen-only) il bus **C1** (OBD 6/14, 500 kbit/s). Da questo modulo prende solo
la modalità DNA (frame `0x384`). I dati del motore (velocità, giri, mappa del pedale) gli arrivano dalla C1, sulla
seriale.

1. **Togli la resistenza da 120 Ω** dal modulo SN65HVD230. Il bus dell'auto è già terminato: con la 120 Ω montata le luci
   non seguivano il manettino DNA.
2. Collega il modulo all'ESP32:

| Modulo SN65HVD230 | NodeMCU ESP-32S |
|---|---|
| RX / RXD (uscita del ricevitore) | **GPIO16** |
| TX / TXD (ingresso del trasmettitore) | **GPIO17** |
| 3V3 | 3V3 |
| GND | GND |

3. Collega CAN-H e CAN-L del modulo al bus **C1** (OBD **6** = CAN-H, **14** = CAN-L), in parallelo alla scheda C1:
   le due coppie di fili si uniscono, non si sostituiscono.
4. Alimenta il modulo **solo a 3,3 V** (dal 3V3 della NodeMCU), mai a 5 V.

> **DA COMPLETARE:** nomi esatti delle piazzole sul modulo SN65HVD230 usato (RXD/TXD, CRX/CTX…), posizione della 120 Ω
> sul modulo e foto.

---

## 2.5 Alimentazione

Tutto il sistema (tre schede ed ESP32) è sul **12 V permanente della presa OBD (pin 16)**, con sonno profondo ad
auto spenta. La massa è sui pin **4** (massa telaio) e **5** (massa segnale) della presa.

1. **Prima di collegare qualsiasi scheda**, porta 12 V all'ingresso dello step-down (al banco con un alimentatore o
   una batteria) e regolalo a **5,0 V** in uscita col tester.
2. Collega il 12 V permanente (OBD pin 16) all'ingresso **+** dello step-down.
3. Collega la massa (OBD pin 4 e/o 5) all'ingresso **−** dello step-down.
4. Dall'uscita a 5 V parte il cavo a Y con le tre spine USB-C: una per scheda (i tre + uniti, i tre − uniti).
5. Alimenta l'ESP32 dall'uscita a 5 V dello step-down: **+** sul pin **VIN**, **−** su **GND**.
6. Ricorda la massa dedicata tra C1 ed ESP32 (punto 2.3).

> **DA COMPLETARE:** pin OBD della massa usato nel prototipo (4, 5 o entrambi) e fusibile sulla linea 12 V (valore e
> posizione, vedi capitolo 1).

Per collegare la C1 al PC (Multiecuscan, flash) si stacca solo la sua spina USB-C dal cavo a Y e si mette il cavo
del PC: C2 e BH restano sullo step-down e la massa della C1 resta comune tramite il filo dedicato verso l'ESP32, che
deve restare alimentato dall'auto. Non c'è conflitto di 5 V perché i + sono uniti solo dentro il cavo a Y.

Con un PC collegato a schede alimentate dall'auto usa un **portatile a batteria, non collegato alla rete elettrica**:
un PC fisso o un caricatore collegato alla presa di casa mette in comune la massa dell'impianto di casa con quella
dell'auto.

### Perché il 12 V permanente

Con il 12 V permanente le schede restano pronte appena l'auto si apre. Il sonno profondo evita di scaricare la batteria.

### Come funziona il sonno

| Chi | Quando si addormenta | Come si sveglia |
|---|---|---|
| Bus CAN dell'auto | circa 30 s dopo la chiusura dell'auto | apertura dell'auto |
| C1 | dopo 60 s di bus muto | primo messaggio CAN |
| C2 e BH | come la C1 | messaggio CAN oppure la C1 che trasmette sulla seriale tra le schede |
| ESP32 | dopo 2 minuti senza frame `0x384` né frame dalla C1 | la C1 che si sveglia e trasmette (GPIO4 va basso) |

- Le schede non tengono sveglio il bus: ad auto chiusa il bus si spegne regolarmente.
- Nelle prove in auto l'ESP32 si è addormentato circa 4 minuti dopo la chiusura e alla riapertura tutto è ripartito
  (app, luci, pedale, funzioni di C2 e BH).
- Ad auto addormentata l'app non si collega: è normale.
- Stima dallo schema: circa 1 mA a 5 V per ogni UCAN in sonno.

### Consumo ad auto chiusa

Sulla mia Giulia, con tutto il sistema montato e il sonno profondo attivo, lasciando l'auto **ferma per 4-5
giorni** la carica della batteria scende dall'**86 % all'80 %** (letta dall'app). È il calo di tutta l'auto, non
solo del sistema: una misura precisa della corrente in sonno non è ancora stata fatta.

In pratica: per soste di qualche giorno non serve fare niente. Per soste lunghe (settimane) controlla la carica
della batteria nella home dell'app o tieni l'auto sotto mantenitore.

---

## 2.6 Luci ZNOOZ e modulo pedale

Non hanno fili verso il sistema: il Ludem Link li comanda via Bluetooth.

- **Luci ZNOOZ Symphony:** montale come da istruzioni del produttore. Il loro indirizzo MAC si imposta dalla seriale
  del Ludem Link con `SET Z MAC` ([capitolo 4.2](04-ludem-link.md#42-mac-delle-luci-znooz)).
- **Modulo pedale (Pedal Sprint UV):** montalo come da istruzioni del produttore. Il Ludem Link si abbina da solo al primo modulo che
  trova (capitolo 4).

> **DA COMPLETARE:** eventuali note di montaggio specifiche per la Giulia (posizione del modulo pedale, delle luci).

---

## 2.7 Montaggio passo passo

Fai tutto **al banco**, con l'auto scollegata.

1. Programma le tre schede (capitolo 3) e scrivi **C1**, **C2**, **BH** su ciascuna con un pennarello o
   un'etichetta.
2. Programma l'ESP32 (capitolo 4) e annota il PIN. Installa l'app sul telefono (capitolo 5), se non l'hai già fatto.
3. Togli la 120 Ω dal modulo SN65HVD230 (2.4).
4. Salda il filo comune sui fori **CK** delle tre schede (2.2).
5. Sulla NodeMCU unisci **GPIO4** e **GPIO5**; salda il filo verso il foro **DO** della C1 e il filo di massa verso la C1
   (2.3). Se la usi, salda la 4,7 kΩ verso il 3V3.
6. Collega il modulo SN65HVD230 alla NodeMCU (GPIO16, GPIO17, 3V3, GND) (2.4).
7. Tara lo step-down a **5,0 V** a vuoto (2.5).
8. Prepara il cavo verso la presa OBD (vedi la nota sul collegamento alla presa nel
   [capitolo 1](01-hardware.md#componenti-obbligatori)). Il minimo è una spina OBD maschio a 16 pin con fili liberi
   (pigtail): servono i pin 3, 4, 5, 6, 11, 12, 13, 14 e 16. Porta 12 V e massa verso lo step-down, le tre coppie CAN
   verso le morsettiere delle schede, la coppia del bus C1 anche verso il SN65HVD230.
9. Fai i controlli col tester (2.8).
10. Collega il cavo a Y alle tre USB-C e il 5 V alla VIN della NodeMCU.
11. Chiudi tutto nella scatola, con i fili fermati (fascette o colla a caldo) perché non tirino sulle saldature dei
    fori P2.
12. Collega all'auto e passa al capitolo 6.

**Se hai il modulo pedale, il primo collegamento all'auto va fatto così:** appena il Ludem Link aggancia il modulo
pedale, l'acceleratore viene **bloccato** e resta bloccato finché non colleghi il telefono abbinato col PIN. Il codice
di sblocco dal volante ancora non c'è: lo crea l'app al primo collegamento. Quindi:

- tieni l'app **già installata** sul telefono e il PIN a portata di mano;
- fai il primo avvio **ad auto ferma**, a motore spento;
- **abbina subito il telefono** (capitolo 5.3) e controlla che il pedale risulti sbloccato;
- **annota il codice di sblocco dal volante** (Funzioni → Pedale → Codice di sblocco dal volante).

Dettagli nel [capitolo 4.5](04-ludem-link.md#45-abbinamento-del-modulo-pedale).

---

## 2.8 Controlli col tester prima di collegare all'auto

Con tutto **staccato** dall'auto e dallo step-down:

| # | Misura | Dove | Risultato atteso |
|---|---|---|---|
| 1 | Continuità | ogni pin della spina OBD ↔ il suo morsetto (6→CAN_H C1, 14→CAN_L C1, 12→CAN_H C2, 13→CAN_L C2, 3→CAN_H BH, 11→CAN_L BH) | continuità solo sul morsetto giusto |
| 2 | Continuità | OBD 6 ↔ CAN-H del SN65HVD230, OBD 14 ↔ CAN-L del SN65HVD230 | continuità |
| 3 | Resistenza | tra CAN-H e CAN-L di ogni coppia, sulla spina OBD | valore alto (migliaia di ohm o più): nessuna 120 Ω inserita. Se leggi circa 120 Ω (o 60 Ω), una terminazione è rimasta inserita |
| 4 | Cortocircuito | tra le coppie di bus diversi (es. 6 ↔ 12, 14 ↔ 3) | circuito aperto |
| 5 | Cortocircuito | OBD 16 ↔ massa (4/5) | circuito aperto |
| 6 | Continuità | foro CK della C1 ↔ CK della C2 ↔ CK della BH | continuità |
| 7 | Cortocircuito | filo CK ↔ filo DO della C1 | circuito aperto |
| 8 | Continuità | ponticello GPIO4+GPIO5 della NodeMCU ↔ foro DO della C1 | continuità |
| 9 | Continuità | GND della NodeMCU ↔ massa della C1 | continuità |

Con lo step-down alimentato a 12 V ma **senza** schede ed ESP32 collegati:

| # | Misura | Dove | Risultato atteso |
|---|---|---|---|
| 10 | Tensione | uscita dello step-down | **5,0 V** |
| 11 | Tensione | su ogni spina USB-C del cavo a Y (+ e −) | 5,0 V, polarità giusta |
| 12 | Tensione | VIN ↔ GND della NodeMCU (filo pronto, NodeMCU staccata) | 5,0 V |

Dopo aver collegato schede ed ESP32 (ancora al banco):

| # | Misura | Dove | Risultato atteso |
|---|---|---|---|
| 13 | Tensione | 3V3 ↔ GND della NodeMCU | circa 3,3 V |
| 14 | Tensione | 3V3 ↔ GND del modulo SN65HVD230 | circa 3,3 V (mai 5 V) |

Se un controllo non torna, non collegare all'auto: cerca prima il filo sbagliato.
