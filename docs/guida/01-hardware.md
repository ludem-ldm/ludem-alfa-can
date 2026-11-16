# 1. Hardware: cosa comprare

**Cosa serve per questo capitolo**

- Nessuno strumento: è la lista della spesa.
- Un'idea di quali funzioni vuoi (luci ambiente e modulo pedale sono facoltativi).

> **Ordine consigliato**
>
> 1. Installa l'app sul telefono: APK della pagina Releases ([capitolo 5](05-app.md); se la userai in Android Auto,
>    direttamente col punto [5.4](05-app.md#54-android-auto-far-comparire-lapp-in-auto)).
> 2. Programma le tre schede ([capitolo 3](03-firmware-schede.md)): dall'app, in **Auto → Officina → Firmware schede**,
>    senza Ludem Link e senza PIN.
> 3. Programma l'ESP32 e annota il PIN ([capitolo 4](04-ludem-link.md)).
> 4. Monta e collega tutto ([capitolo 2](02-collegamenti.md)).
> 5. Abbina il telefono col PIN ([capitolo 5.3](05-app.md#53-primo-collegamento-con-il-pin)).
> 6. Fai le prove in auto ([capitolo 6](06-primo-avvio.md)).

---

## Come è fatto il sistema

![Schema a blocchi del sistema](../img/schema-sistema.svg)

- Tre schede STM32 (**C1**, **C2**, **BH**), ognuna su un bus CAN diverso dell'auto, tutti presi dalla presa OBD.
- La C1 è la scheda principale: parla con C2 e BH su una seriale a un filo e con il Ludem Link su un'altra seriale
  a un filo.
- Un ESP32, il **Ludem Link**: parla con l'app via Bluetooth LE, con la C1 via seriale e con le luci e il modulo
  pedale via Bluetooth. Con un modulo CAN SN65HVD230 ascolta anche il bus C1, per sapere la modalità DNA.
- Uno step-down porta il 12 V permanente della presa OBD a 5 V per tutto il sistema. Ad auto chiusa tutto va in sonno
  profondo.
- L'app **Ludem Alfa Can** sul telefono e su Android Auto.

Il progetto è stato sviluppato e provato su una **Alfa Romeo Giulia 2.2 diesel**.

La piedinatura della presa OBD (bus C1, C2 e BH) è la stessa per Giulia e Stelvio, secondo la documentazione di
BACCAble. Le funzioni sono state provate solo sulla Giulia 2.2 diesel.

> **DA COMPLETARE:** compatibilità con altre motorizzazioni (benzina, Quadrifoglio), con lo Stelvio e con gli anni
> di produzione più recenti (vedi la nota sul gateway di sicurezza nel capitolo 2.1).

---

## Componenti obbligatori

| Q.tà | Componente | Note |
|---|---|---|
| 3 | **FYSETC UCAN V1.0** | STM32F072**CB**T6 (128 KB di flash), transceiver SN65HVD230, morsettiera CAN e USB-C. Diventano C1, C2 e BH. |
| 1 | **NodeMCU ESP-32S** | È il Ludem Link. Ha la USB (CP2102) per il flash e la seriale. In questa guida i pin si chiamano col numero GPIO (GPIO4, GPIO5, GPIO16, GPIO17): sulla scheda la scritta può essere P4, IO4, D4…; GPIO16 a volte è scritto RX2 e GPIO17 TX2. |
| 1 | Modulo CAN **SN65HVD230 (venduto anche come "VP230")** a 3,3 V | Il "modulo CAN blu" per l'ESP32. Va **tolta la resistenza da 120 Ω** (capitolo 2.4). |
| 1 | Step-down 12 V → 5 V | Alimenta le tre schede e l'ESP32 dal 12 V permanente della presa OBD. Meglio un modello **senza display** (consuma meno, conta perché resta sempre alimentato). |
| 1 | Cavo a Y con tre spine USB-C | Dallo step-down alle tre UCAN. |
| 1 | Collegamento alla presa OBD | Per prendere 12 V, massa e i tre bus CAN: servono i pin 3, 4, 5, 6, 11, 12, 13, 14, 16 (capitolo 2). Il modo più semplice è una spina OBD maschio a 16 pin con fili liberi (pigtail). |
| — | Filo sottile (consigliati colori diversi), stagno, guaina termorestringente | Per la seriale tra le schede, il filo ESP32 ↔ C1, la massa dedicata e il modulo SN65HVD230. |
| 1 | Cavo USB OTG (USB-C o micro-USB, secondo il telefono) | Per aggiornare il firmware delle schede dal telefono. |
| 1 | Cavo USB per l'ESP32 | Per il flash dal PC e per leggere il PIN sulla seriale. |

> **DA COMPLETARE:** marca e modello dello step-down usato, corrente minima in uscita, campo della tensione di
> ingresso. Il consumo del sistema non è ancora stato misurato.

> **DA COMPLETARE:** fusibile sulla linea 12 V (valore e posizione), non ancora indicato per il montaggio
> attuale. Come riferimento, il PCB unico in progettazione prevede un fusibile ripristinabile da 0,75 A
> sull'ingresso 12 V.

> **DA COMPLETARE:** come ci si collega alla presa OBD nel prototipo, e codice o modello del cavo usato. Le strade
> possibili sono: un cavo con spina OBD da un lato e fili liberi dall'altro (come nello schema originale di
> BACCAble), oppure una prolunga OBD con sdoppiatore per lasciare libera la presa per la diagnosi.

> **DA COMPLETARE:** scatola. Le schede del prototipo stanno in una scatola stampata in 3D: indicare se i file STL
> saranno pubblicati e dove.

### Perché proprio le FYSETC UCAN V1.0

Il firmware è derivato da BACCAble, che funziona su varie schede "CANable" con STM32F072. Questa guida però descrive
**solo le FYSETC UCAN V1.0**: i fori usati per la seriale tra le schede e per il collegamento all'ESP32 (connettore P2)
sono quelli di questa scheda. Con schede diverse i punti di saldatura cambiano.

- Serve la versione **CB** (128 KB di flash) dello STM32F072 su **tutte e tre** le schede. Nella C1 il programma
  può arrivare fino a 120 KB (oggi ne usa circa 64): sopra ci sono statistiche e impostazioni. C2 e BH usano anche la
  flash oltre i primi 64 KB: da `0x08010000` c'è la memoria dei file di registro, e la BH tiene le sue impostazioni
  in fondo alla flash.
- Schema della scheda: repository GitHub `FYSETC/UCAN`, file `Hardware/UCAN V1.0 SCH.pdf` e `Component Position.pdf`.
- Lo schema della "PCB dedicata" BACCAble originale **non vale** per le UCAN: non usarlo come riferimento.

Un PCB unico (tre STM32, ESP32 e alimentazione su una sola scheda, con spina OBD) è in progettazione: non è ancora
disponibile e questa guida descrive solo il montaggio con le schede separate.

---

## Componenti facoltativi

| Q.tà | Componente | A cosa serve |
|---|---|---|
| 1 | Resistenza **4,7 kΩ** (a fori passanti) | Pull-up sulla linea ESP32 ↔ C1. Il sistema funziona anche senza (bastano i pull-up interni), ma è consigliata contro i disturbi. |
| 1 | Luci ambiente **ZNOOZ Symphony** | Il Ludem Link cambia il colore in base alla modalità DNA (colori e luminosità si scelgono dall'app). |
| 1 | **Modulo pedale** (Pedal Sprint UV) | La funzione pedale è stata ideata usando questo modulo, fatto comunicare con Ludem Alfa Can: risposta dell'acceleratore per modalità DNA, comandata dal Ludem Link, con blocco dell'acceleratore ad auto spenta. |

Il modulo pedale è stato provato con il firmware **8.5**. Il blocco dell'acceleratore ad auto spenta usa comandi
che esistono dal firmware 8 in poi.

> **DA COMPLETARE:** se i moduli pedale con firmware più vecchio dell'8 funzionano almeno per le mappe (non provato).

---

## Attrezzi

| Attrezzo | Per cosa |
|---|---|
| Saldatore a punta fine e stagno | Fili sui fori del connettore P2 delle UCAN e sulla NodeMCU |
| Dissaldatore o treccia | Togliere la resistenza da 120 Ω dal modulo SN65HVD230 |
| Tester (multimetro) | Taratura dello step-down a 5 V e controlli di continuità e cortocircuiti (capitolo 2.7) |
| Cacciavite piccolo | Morsettiere CAN delle UCAN, trimmer dello step-down |
| Spelafili, pistola termica o accendino | Fili e guaina |
| PC con cavo USB | Firmware dell'ESP32 e monitor seriale |

Tutte le saldature del progetto sono su fori o piazzole grandi: non servono saldature su componenti SMD piccoli,
tranne la rimozione della 120 Ω dal modulo SN65HVD230.

---

## Telefono e auto

- Telefono **Android 12 o più recente** (l'app richiede minSdk 31) con Bluetooth LE.
- Per Android Auto: auto con Android Auto e l'app Android Auto aggiornata sul telefono.
- Un PC (Linux, Windows o macOS) per caricare i firmware e installare l'app con adb.

---

## Licenze

| Parte | Licenza |
|---|---|
| App Android e firmware del Ludem Link | gratuiti per uso personale, tutti i diritti riservati: [`LICENSE.md`](../../LICENSE.md) |
| Firmware delle schede C1, C2, BH | deriva da **BACCAble** di **Gaucholivido – Tr3ma**: licenza BACCAble, **vietato l'uso commerciale** |

I testi delle licenze di BACCAble e degli altri componenti sono in [`LICENZE-TERZE-PARTI.md`](../../LICENZE-TERZE-PARTI.md).

---

## Avvertenza

Questo progetto modifica il comportamento di centraline dell'auto attraverso il bus CAN. È fornito senza alcuna
garanzia: lo usi a tuo rischio e sotto la tua responsabilità, nel rispetto del codice della strada e delle norme
vigenti. L'avvertenza originale di BACCAble è nel suo
[repository](https://github.com/gaucho1978/BACCAble).
