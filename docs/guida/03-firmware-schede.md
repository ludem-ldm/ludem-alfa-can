# 3. Firmware delle schede C1, C2 e BH

**Cosa serve per questo capitolo**

- I firmware già pronti della pagina **Releases** (punto 3.2).
- Per il flash, uno dei due:
  - il telefono con l'app **Ludem Alfa Can** e un cavo **USB OTG**. Installa prima l'app (APK della pagina
    Releases, capitolo [5.2](05-app.md#52-installare-sul-telefono-solo-telefono)): **Auto → Officina → Firmware schede** funziona anche senza Ludem Link e senza PIN; oppure
  - un PC con **dfu-util** e un cavo USB. Su Windows la scheda in DFU richiede il driver **WinUSB** (si installa con
    Zadig).
- Le tre FYSETC UCAN V1.0.

---

## 3.1 Tre schede, tre firmware

Ogni scheda ha il suo firmware:

| Firmware | Scheda | Flash usata |
|---|---|---|
| C1 | scheda C1 (linea motore, collegata al Ludem Link) | limite 120 KB; oggi ne usa circa 64 |
| C2 | scheda C2 (linea ESC/TC, Dyno) | limite 64 KB |
| BH | scheda BH (linea quadro, specchietti) | limite 64 KB |

I limiti sono lo spazio massimo per il programma, non l'uso reale. Tutte e tre le schede devono avere lo STM32F072**CB**
(128 KB): C2 e BH usano anche la flash da `0x08010000` in su.

Rispetto a BACCAble 3.2.4 originale:

- la **C1** non ha più il menu sul quadro: impostazioni, comandi e lettura dei parametri passano dall'app;
- **C2 e BH** sono l'originale più la parte che serve all'interfaccia per Multiecuscan. Con il firmware originale su
  C2/BH quella modalità raggiunge solo le centraline della linea C1.

### Immobilizzatore di BACCAble (acceso di fabbrica)

La C1 contiene l'immobilizzatore di BACCAble ed è **acceso di fabbrica**.

- **Cosa fa:** a motore spento, se uno strumento di diagnosi apre una sessione con l'RF Hub (la centralina della
  chiave), la C1 lo considera un tentativo di furto: interrompe la comunicazione con l'RF Hub per circa 10 s e fa
  partire l'allarme. A motore acceso non interviene.
- **Diagnosi:** la lettura e la cancellazione errori dell'app non lo fanno scattare. Prima di usare uno strumento di
  diagnosi esterno a motore spento, spegni l'immobilizzatore oppure accendi il motore.
- **Come si accende e si spegne:** motore acceso, cambio in folle, cruise control spento. Tieni premuto **+** sulla
  leva del cruise control per circa **30 s**. Il quadro lampeggia **3 volte** se l'immobilizzatore si è acceso,
  **6 volte** se si è spento. La scelta resta salvata nella C1. Dall'app non si cambia.
- **All'accensione della C1** (prima installazione, o dopo che è rimasta senza corrente) con l'immobilizzatore acceso,
  la luminosità del quadro può lampeggiare **una volta**.

---

## 3.2 File già pronti

Nella pagina **Releases** del repository ci sono i firmware delle tre schede, già compilati:

| File | Scheda | Come si carica |
|---|---|---|
| `ludem-alfa-can-C1-<versione>.elf` | C1 | dal telefono (punto 3.4, consigliato) |
| `ludem-alfa-can-C2-<versione>.elf` | C2 | dal telefono |
| `ludem-alfa-can-BH-<versione>.elf` | BH | dal telefono |
| `ludem-alfa-can-C1/C2/BH-<versione>.bin` | la scheda del nome | dal PC con dfu-util (punto 3.5) |

`<versione>` è la versione del rilascio, per esempio `ludem-alfa-can-C1-0.4.2.elf`.

Dalla 0.4.2 ogni firmware porta **dentro di sé** la sigla della sua scheda e la versione (`LUDEM-BOARD=C1 Ludem 0.4.2
(BACCAble 3.2.4)`): l'app la legge e rifiuta il file di un'altra scheda anche se è stato rinominato. Per i firmware
più vecchi, senza questa sigla, l'app controlla il nome del file: rifiuta quello che indica un'altra scheda e avvisa
negli altri casi, ma permette di scriverlo.

## 3.3 Mettere una scheda in DFU

Il flash passa dal bootloader USB (DFU) dello STM32. L'SWD della C1 non si può usare (il pin PA13 è il collegamento
con l'ESP32).

1. Stacca la spina USB-C della scheda dal cavo a Y (la scheda resta senza alimentazione).
2. Tieni premuto il tasto **BOOT** della scheda.
3. Collega la scheda al telefono (cavo OTG) o al PC (cavo USB) sulla sua USB-C.
4. Rilascia BOOT.

La morsettiera CAN e i fili sui fori P2 possono restare collegati. Se vuoi programmare le schede al banco prima del
montaggio (consigliato), basta la scheda nuda col cavo USB.

Su Linux puoi controllare che la scheda sia in DFU con `lsusb`: deve comparire il dispositivo `0483:df11`
(STMicroelectronics, bootloader DFU).

> **DA COMPLETARE:** foto della UCAN V1.0 con il tasto BOOT indicato.

---

## 3.4 Flash dal telefono (consigliato)

L'app **Ludem Alfa Can** accetta direttamente il file `.elf`. Vengono cancellate solo le pagine del firmware:
**impostazioni e statistiche restano**.

Guida completa con le schermate, i messaggi dei controlli e i problemi frequenti:
[Firmware delle schede dal telefono](../funzioni/firmware-schede.md).

1. Copia i tre `.elf` sul telefono, per esempio nella cartella **Download**: col cavo USB e il telefono in modalità
   "trasferimento file", oppure da PC con `adb push ludem-alfa-can-C1-<versione>.elf /sdcard/Download/`.
2. Nell'app: scheda **Auto** → sezione **Officina** → **Firmware schede**.
3. Scegli la scheda (C1, C2 o BH) e il file `.elf`. L'app controlla:
   - che il file parta dalla flash;
   - che non superi il limite della scheda (120 KB per la C1, 64 KB per C2 e BH);
   - che il firmware sia per la scheda scelta: dalla sigla scritta **dentro il file** (firmware dalla 0.4.2) e mostra
     "Firmware C1 · Ludem 0.4.2 (BACCAble 3.2.4)"; per i firmware più vecchi, dal nome (se non indica nessuna
     scheda, avvisa).
4. Tocca **Avanti** e metti la scheda in DFU (punto 3.3), collegata al telefono col cavo OTG.
5. Consenti l'accesso USB quando il telefono lo chiede.
6. Tocca **Scrivi il firmware**. Non staccare la scheda e non chiudere l'app.
7. A fine scrittura la scheda riparte col firmware nuovo: staccala dal telefono e rimetti la sua spina USB-C nel cavo a Y.
   Per la C1 la pagina confronta la versione scritta con quella che la scheda manda all'app quando torna in
   comunicazione ("La C1 risponde con la versione scritta").

Il file scelto resta ricordato per ogni scheda: la volta dopo basta confermare.

Se la scrittura non riesce, la scheda resta nel bootloader: ricollegala in DFU e riprova.

> **Attenzione (C1):** finché la C1 è staccata, il Ludem Link non riceve dati. Dopo il flash, con la scheda rimontata,
> controlla che l'app si ricolleghi e che **l'auto acceleri** (vedi capitolo 6).

---

## 3.5 Flash dal PC con dfu-util

Metti la scheda in DFU (punto 3.3), collegata al PC.

```bash
dfu-util -d 0483:df11 -a 0 -s 0x08000000:leave -D ludem-alfa-can-C1-<versione>.bin
```

Usa il file della scheda che stai programmando (C1, C2 o BH). Su Linux può servire `sudo`; su Windows serve il
driver WinUSB (Zadig).

Dopo il flash stacca la scheda dal PC e rimetti la sua spina USB-C nel cavo a Y.

Impostazioni e statistiche della C1 restano: stanno in fondo alla flash, da `0x0801E000`, e dfu-util cancella solo le
pagine che scrive. Il `.bin` della C1 è lungo circa 64 KB e finisce poco dopo `0x08010000`, molto prima. **Non** usare
l'opzione `:mass-erase`, che cancella tutto.

---

## Licenza

Il firmware delle schede deriva da **BACCAble** di **Gaucholivido – Tr3ma** ed è distribuito con la licenza BACCAble
([`LICENZE-TERZE-PARTI.md`](../../LICENZE-TERZE-PARTI.md)): attribuzione obbligatoria, **uso commerciale vietato**.
