# Ludem Alfa Can

[English](README.en.md) · **Italiano**

<p>
  <a href="https://github.com/ludem-ldm/ludem-alfa-can/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/ludem-ldm/ludem-alfa-can?label=release"></a>
  <img alt="Gratuita per uso personale" src="https://img.shields.io/badge/licenza-uso%20personale-blue">
  <img alt="Android 12+" src="https://img.shields.io/badge/Android-12%2B-3ddc84?logo=android&logoColor=white">
  <img alt="Android Auto" src="https://img.shields.io/badge/Android%20Auto-supportato-4285f4">
  <img alt="Alfa Romeo Giulia" src="https://img.shields.io/badge/Alfa%20Romeo-Giulia-9b1b30">
</p>

**La tua Alfa Romeo Giulia, comandata dal telefono e da Android Auto.**

Un progetto di **LDM**: l'ho ideato, progettato e sviluppato da zero sulla mia Giulia.

<p align="center">
  <img src="docs/img/panoramica.webp" width="100%" alt="Ludem Alfa Can in breve: Android Auto, pedale, luci ambiente, salute e avvisi, errori centraline, Multiecuscan, firmware delle schede, pista e comfort">
</p>
<p align="center"><em>Cosa fa, in breve (schermate in modalità demo: i valori sono simulati).</em></p>

La Giulia ha molte più funzioni di quelle che lascia usare: dentro le sue centraline ci sono la modalità banco a
rulli, il controllo di stabilità e trazione, la trazione integrale, i finestrini, gli specchietti, decine di
parametri del motore.

**Ludem Alfa Can** le porta tutte su un'app Android scritta apposta, sul telefono e sullo schermo dell'auto con
Android Auto. Per farlo ho costruito un sistema completo:

- l'**app** Ludem Alfa Can, con il cruscotto di Android Auto, la salute dell'auto, la diagnosi e tutte le funzioni;
- il **Ludem Link**, un ESP32 con un modulo CAN SN65HVD230 che fa da ponte tra l'app (Bluetooth protetto da PIN),
  le schede dell'auto e due accessori: il modulo pedale **Pedal Sprint UV** e le luci ambiente **ZNOOZ Symphony**,
  fatti comunicare con il sistema;
- il **protocollo** che tiene insieme app, Ludem Link e schede;
- un **firmware nuovo per la scheda principale (C1)**: niente più menu sul quadro, tutto comandato dall'app, con
  lettura e cancellazione degli errori delle centraline, Multiecuscan dalla USB su tutte e tre le linee e sonno
  profondo sul 12 V permanente;
- l'**hardware**: tre schede CAN e l'ESP32 sulla presa OBD, con gli schemi dei collegamenti e la guida per
  costruirlo.

Il firmware delle tre schede parte da quello del progetto **BACCAble** (vedi [Basato su e ringraziamenti](#basato-su-e-ringraziamenti)).

### Una giornata con Ludem Alfa Can

- **Apri l'auto**: il telefono si collega da solo al Ludem Link, l'acceleratore si sblocca, le luci ambiente
  prendono il colore della modalità DNA.
- **Avvii e parti**: su Android Auto c'è un cruscotto che cambia con il manettino. In Natural autonomia, motore e DPF,
  in Dynamic coppia, potenza e turbo, in Race giri, marcia e massimi. Sempre in vista la pressione dell'olio.
- **Giri il manettino**: cambiano insieme il cruscotto, il colore delle luci e, se vuoi, la risposta
  dell'acceleratore, che puoi regolare per ogni posizione.
- **In pista**, ad auto ferma: un tasto rapido prepara RACE o LAUNCH, con la schermata del launch che segue la
  coppia fino al rilascio e cronometra lo 0-100.
- **Durante il viaggio** l'app tiene d'occhio l'auto: rigenerazioni del filtro antiparticolato, olio, batteria,
  errori delle centraline. Se qualcosa peggiora, te lo dice con una notifica.
- **Parcheggi e spegni**: l'acceleratore si blocca. Lo riapre solo il tuo telefono o il tuo codice personale sui
  tasti del cruise control.

### In evidenza

| | |
|---|---|
| **Android Auto** | cruscotto per ogni modalità DNA, tasti rapidi, launch con cronometro, parametri dal vivo |
| **Pedale** | risposta dell'acceleratore per ogni posizione del manettino, blocco a quadro spento |
| **Luci ambiente** | un colore per ogni modalità DNA, con anteprima sulla foto dell'abitacolo |
| **Salute dell'auto** | diario della manutenzione, scadenze, storico di olio, DPF e batteria, analisi a fine viaggio |
| **Diagnosi** | [errori delle centraline](docs/funzioni/diagnosi.md) in circa 15 secondi, con descrizione in italiano e stato; cancellazione con rilettura di verifica, anche da Android Auto; [Multiecuscan](docs/funzioni/multiecuscan.md) sul PC dalla USB della scheda C1, con le centraline di tutte e tre le linee |
| **Comfort** | Start&Stop spento, finestrini col telecomando, specchietto in retromarcia, ACC con i tasti del cruise |
| **Officina** | [firmware di C1, C2 e BH aggiornato dal telefono](docs/funzioni/firmware-schede.md) col cavo OTG, senza PC; Multiecuscan guidato passo passo; registro eventi, esportazione dei dati |

### Un'auto che si controlla da sola

Le notifiche di Ludem Alfa Can non sono semplici spie: dietro c'è un **controllo attivo** che lavora mentre guidi e
a fine viaggio, confronta le letture con i valori normali della **tua** auto e ti avvisa solo quando c'è qualcosa di
nuovo o di peggiorato.

- **Mentre guidi, in tempo reale.** L'app tiene d'occhio i valori che legge e manda una notifica quando uno resta
  fuori specifica: temperatura dell'acqua oltre 110 °C, cambio oltre 120 °C, gas di scarico oltre 830 °C,
  intasamento del DPF, batteria, AdBlue, livello e qualità dell'olio. Ogni soglia ha un tempo di attesa (da 5 a 30
  secondi) per non scattare per un picco.
- **Pressione dell'olio, sempre sotto controllo.** Si legge anche se non l'hai scelta tra i parametri, con un filtro
  contro i falsi allarmi. E l'app **impara la pressione al minimo della tua auto** a olio caldo, fascia per fascia di
  temperatura: se col tempo cala di 0,4 bar o più rispetto al tuo riferimento, ti avvisa prima che diventi un guasto.
- **Rigenerazioni del filtro antiparticolato.** La notifica compare appena l'auto inizia a rigenerare, mostra
  l'avanzamento e la durata, e ti avverte se spegni il motore a metà (da evitare).
- **A fine viaggio, l'analisi.** Spento il motore, l'app incrocia il diario della manutenzione con lo storico che
  registra da sola e cerca i segnali che da soli non si notano: livello dell'olio che sale (possibile gasolio
  nell'olio), consumo d'olio, qualità in calo, pressione al minimo che scende nel tempo, rigenerazioni sempre più
  frequenti, ravvicinate o interrotte, batteria debole all'avviamento, errori delle centraline che tornano dopo la
  cancellazione, scadenze della manutenzione.
- **Niente rumore.** Una cosa già segnalata non torna finché non peggiora, e le notifiche della salute non arrivano mai
  in marcia. Gli avvisi compaiono anche nella home e su Android Auto.

Tutte le soglie e i casi: [Notifiche](docs/funzioni/notifiche.md) · [Salute dell'auto](docs/funzioni/salute.md)

**Sullo schermo dell'auto.** Su Android Auto il problema del momento compare accanto al nome della modalità, sempre
in vista: rigenerazione del filtro con l'avanzamento, Dyno accesa fuori da RACE (ESC, TC e ABS spenti), launch
armato, pressione dell'olio bassa ("OLIO BASSO · FERMATI", lampeggiante). Le notifiche dell'app arrivano anche come
avvisi a comparsa di Android Auto, e nel Menu c'è l'elenco Avvisi.

| Rigenerazione DPF | Dyno accesa | Launch armato |
|---|---|---|
| ![Rigenerazione DPF in corso](docs/img/aa-dpf.webp) | ![Dyno accesa fuori da RACE](docs/img/aa-dyno.webp) | ![Launch armato](docs/img/aa-launch-armato.webp) |

**Sul telefono.** Gli avvisi in cima alla home, la Salute con le cose da controllare e la loro fonte, le notifiche
con l'avanzamento della rigenerazione.

<p align="center">
  <img src="docs/img/home-avvisi.webp" width="24%" alt="Home con avvisi: errori presenti, salute da controllare, gomma bassa">
  <img src="docs/img/salute-avvisi.webp" width="24%" alt="Salute dell'auto: rigenerazioni ravvicinate, errori ricorrenti">
  <img src="docs/img/aa-riquadro-dpf.webp" width="28%" alt="Riquadro di Android Auto con la rigenerazione DPF">
</p>
<p align="center"><img src="docs/img/notifiche.webp" width="45%" alt="Notifiche: rigenerazione DPF in corso"></p>
<p align="center"><em>Situazioni ricreate in modalità demo.</em></p>

Qui trovi l'app, i firmware delle tre schede e del Ludem Link già pronti, gli schemi dei collegamenti e una guida
passo passo per costruirlo. Il codice sorgente non è pubblicato: i file da installare sono nella pagina
[Releases](https://github.com/ludem-ldm/ludem-alfa-can/releases/latest).

> **Requisiti**
> - Alfa Romeo Giulia (provato solo sulla 2.2 diesel).
> - Telefono Android 12 o più recente; Android Auto è facoltativo.
> - Saper saldare e usare un PC (caricare firmware, usare adb).

## Scarica

Nella pagina [**Releases**](https://github.com/ludem-ldm/ludem-alfa-can/releases/latest) ci sono i file già pronti:

| File | Cos'è | Come si installa |
|---|---|---|
| `ludem-alfa-can-<versione>.apk` | l'app per telefono e Android Auto | [guida 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto): dal PC con adb, così compare anche in auto |
| `ludem-alfa-can-C1/C2/BH-<versione>.elf` | firmware delle tre schede | [guida 3.4](docs/guida/03-firmware-schede.md#34-flash-dal-telefono-consigliato): dall'app, col cavo OTG |
| `ludem-alfa-can-C1/C2/BH-<versione>.bin` | gli stessi, per dfu-util | [guida 3.5](docs/guida/03-firmware-schede.md#35-flash-dal-pc-con-dfu-util) |
| `ludem-link-<versione>-completo.bin` / `-app.bin` | firmware del Ludem Link (ESP32): prima installazione / aggiornamenti | [guida 4.3](docs/guida/04-ludem-link.md#43-caricare-il-firmware) |

`sideload_aa.sh` installa l'APK dal PC (Linux e macOS) in modo che compaia in Android Auto
([guida 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto)). `SHA256SUMS` contiene le impronte dei
file per controllarli.

## Android Auto

Un cruscotto unico che cambia colore e valori con il manettino DNA, disegnato a tutto schermo e usabile con la
manopola. In alto il Menu e i tasti rapidi, in basso il loro stato e la mappa del pedale.

| Natural | Advanced Efficiency |
|---|---|
| ![Natural](docs/img/aa-natural.webp) | ![Advanced Efficiency](docs/img/aa-advanced.webp) |
| consumo, media, autonomia · motore, DPF, olio | consumo, media, km del viaggio · DPF, batteria, motore |
| **Dynamic** | **Race** |
| ![Dynamic](docs/img/aa-dynamic.webp) | ![Race](docs/img/aa-race.webp) |
| coppia, potenza, turbo · velocità, motore, olio | giri e marcia, coppia e potenza con i massimi · turbo, cambio, olio |

| Launch | Parametri | Pneumatici |
|---|---|---|
| ![Launch](docs/img/aa-launch.webp) | ![Parametri](docs/img/aa-parametri.webp) | ![Pneumatici](docs/img/aa-pneumatici.webp) |
| freni anteriori bloccati, rilascio alla coppia scelta, cronometro 0-100 | gli 8 parametri scelti sul telefono | **Pneumatici (in sviluppo)**: pressione e temperatura delle gomme |

Anche nel riquadro della home di Android Auto e quando l'auto non è collegata:

<p align="center">
  <img src="docs/img/aa-riquadro.webp" width="38%" alt="Riquadro nella home di Android Auto">
  <img src="docs/img/aa-offline.webp" width="58%" alt="Senza dati dall'auto">
</p>

*Schermate in modalità demo: i valori sono simulati.*

**Per farla comparire in auto** l'app va installata dal PC con adb, perché non arriva dal Play Store: sono 6 passi,
spiegati in [guida 5.4](docs/guida/05-app.md#54-android-auto-far-comparire-lapp-in-auto) (Windows, macOS e Linux).

Tutto su Android Auto: [docs/funzioni/android-auto.md](docs/funzioni/android-auto.md) ·
tasti rapidi e funzioni rapide (RACE, LAUNCH): [docs/funzioni/tasti-rapidi.md](docs/funzioni/tasti-rapidi.md)

## Sul telefono

<p align="center">
  <img src="docs/img/home.webp" width="19%" alt="Home">
  <img src="docs/img/funzioni.webp" width="19%" alt="Funzioni">
  <img src="docs/img/pedale.webp" width="19%" alt="Pedale">
  <img src="docs/img/luci.webp" width="19%" alt="Luci ambiente">
  <img src="docs/img/parametri.webp" width="19%" alt="Parametri">
</p>
<p align="center">
  <img src="docs/img/salute.webp" width="19%" alt="Salute dell'auto">
  <img src="docs/img/errori.webp" width="19%" alt="Errori centraline">
  <img src="docs/img/pneumatici.webp" width="19%" alt="Pneumatici">
  <img src="docs/img/tasti-rapidi.webp" width="19%" alt="Tasti rapidi">
  <img src="docs/img/officina.webp" width="19%" alt="Multiecuscan">
</p>
<p align="center"><em>Schermate in modalità demo: i valori sono simulati.</em></p>

- **Auto**: stato del collegamento, modalità DNA, batteria, km del quadro, salute, comandi rapidi del pedale e delle luci, avvisi.
- **Pedale**: ideata usando il modulo pedale **Pedal Sprint UV**, fatto comunicare con Ludem Alfa Can. Risposta
  dell'acceleratore per ogni posizione del manettino. A quadro spento e auto ferma l'acceleratore si
  blocca; lo sblocca il tuo telefono o il tuo **codice personale** sui tasti del cruise control. Il blocco è un
  deterrente, non un antifurto (vedi [Stato e limiti](#stato-e-limiti)).
- **Luci ambiente**: colore per ogni modalità DNA e luminosità, con l'anteprima sulla foto dell'abitacolo.
- **Guida, Pista, Comfort**: ACC con i tasti del cruise, ripartenza in coda, HAS con il tasto LANE, avviso di rigenerazione
  sul quadro, schermata Race, coppia del launch, spia del cambio marcia, niente Start&Stop, finestrini con il telecomando,
  specchietto in retromarcia, cicalino delle cinture, stop al lampeggio dei km sul quadro.
- **Salute dell'auto**: diario della manutenzione, scadenze, storico registrato in automatico (olio, DPF, batteria, errori)
  e analisi a fine viaggio.
- **Errori centraline**: ricerca, lettura e cancellazione degli errori delle centraline della linea principale (C1).
- **Parametri**: fino a 8 valori del motore dal vivo, con i colori delle soglie.
- **Officina**: Multiecuscan sulla USB della scheda C1, aggiornamento del firmware delle schede col cavo OTG, registro
  eventi.
- **Dati dell'app** (in Sistema): esportazione e importazione di diario, storico e preferenze.
- **Notifiche**: rigenerazione DPF con l'avanzamento, olio fuori specifica, pneumatici, manutenzione e salute, anche su
  Android Auto. <img src="docs/img/notifiche.webp" width="300" alt="Notifiche" align="right">

Tutte le funzioni, pagina per pagina: [docs/funzioni](docs/funzioni/README.md) ·
[telefono](docs/funzioni/telefono.md) · [notifiche](docs/funzioni/notifiche.md) ·
[impostazioni e comandi](docs/funzioni/impostazioni.md) · [salute](docs/funzioni/salute.md) ·
[pedale e luci](docs/funzioni/pedale-e-luci.md)

<br clear="right">

## L'officina nel telefono

Tre lavori da officina, senza comprare interfacce a parte.

### Multiecuscan dalla scheda C1

Un tocco nell'app e la scheda C1 diventa un'**interfaccia ELM327** sulla sua USB-C: colleghi il portatile e apri
Multiecuscan per diagnosi approfondita, attivazioni e configurazioni come l'allineamento proxi. La C1 gira da sola le
richieste a C2 e BH, quindi raggiungi le centraline di **tutte e tre le linee** senza cavetti. Una procedura guidata in
6 passi controlla auto ferma e motore spento, aspetta il PC e alla fine rimette tutto com'era.

<p align="center">
  <img src="docs/img/mes-pc.webp" width="30%" alt="Multiecuscan: collega il PC alla scheda C1">
  <img src="docs/img/mes-attiva.webp" width="30%" alt="Multiecuscan: sessione attiva">
</p>

Tutto su [Multiecuscan dalla scheda C1](docs/funzioni/multiecuscan.md).

### Errori delle centraline

In circa 15 secondi l'app cerca le centraline della linea principale (C1) e legge i loro errori: codice, descrizione in italiano e stato
(**presente**, **memorizzato**, **in verifica**). Cancelli una centralina o tutte, ad auto ferma, e l'app rilegge
subito: se un errore torna, il guasto c'è ancora. In Android Auto vedi le centraline con errori e hai il comando
**Cancella errori**; gli errori che tornano finiscono nella Salute dell'auto.

<p align="center">
  <img src="docs/img/errori.webp" width="30%" alt="Elenco delle centraline">
  <img src="docs/img/diag-ecu.webp" width="30%" alt="Errori di una centralina">
</p>

Tutto su [Errori delle centraline](docs/funzioni/diagnosi.md).

### Firmware delle schede

Aggiorni **C1, C2 e BH** dal telefono con un cavo OTG, senza PC: scegli il file `.elf` delle Releases, tieni premuto
BOOT mentre colleghi la scheda e tocchi **Scrivi il firmware**. L'app controlla il file prima di scrivere, anche
**dal contenuto** (un firmware per un'altra scheda viene rifiutato anche se rinominato), cancella solo lo spazio del
programma, **rilegge tutto per verificare** e fa ripartire la scheda. Impostazioni e statistiche
restano.

<p align="center">
  <img src="docs/img/firmware-file.webp" width="30%" alt="File scelto e controllato">
  <img src="docs/img/firmware-dfu.webp" width="30%" alt="Scheda in DFU">
</p>

Tutto su [Firmware delle schede dal telefono](docs/funzioni/firmware-schede.md).

## L'hardware

![Schema a blocchi](docs/img/schema-sistema.svg)

- **3 schede FYSETC UCAN** (STM32F072), una per bus CAN: C1 (motore), C2 (ESC/TC, Dyno), BH (quadro, specchietti).
- **1 ESP32** (NodeMCU ESP-32S), il Ludem Link: ponte tra l'app e le schede, comanda via Bluetooth le luci ZNOOZ
  Symphony e il modulo pedale.
- **1 modulo CAN SN65HVD230** (transceiver a 3,3 V, venduto anche come "VP230") collegato all'ESP32 su GPIO16/GPIO17:
  ascolta il bus C1 per leggere la modalità DNA. Va tolta la sua resistenza da 120 Ω.
- Tutto alimentato dal 12 V permanente della presa OBD, con sonno profondo ad auto spenta.

Schema dei fili, pin per pin: [docs/guida/02-collegamenti.md](docs/guida/02-collegamenti.md)

## Costruirlo: la guida

1. [Hardware: cosa comprare](docs/guida/01-hardware.md)
2. [Collegamenti](docs/guida/02-collegamenti.md): schema completo, montaggio, controlli col tester
3. [Firmware delle schede C1, C2 e BH](docs/guida/03-firmware-schede.md)
4. [Ludem Link (ESP32)](docs/guida/04-ludem-link.md)
5. [App Ludem Alfa Can](docs/guida/05-app.md): installazione, abbinamento, Android Auto
6. [Primo avvio in auto](docs/guida/06-primo-avvio.md)

## Stato e limiti

- **Pneumatici**: la lettura delle pressioni è ancora in sviluppo. Le schermate (telefono e Android Auto) sono pronte,
  ma il firmware della scheda C1 non legge ancora le pressioni: per ora mostrano "nessun dato".
- **Consumo e Media viaggio** in Android Auto restano a "—" con l'auto vera: la lettura del consumo dalla centralina
  motore non è ancora affidabile. Nella demo i valori ci sono.
- **Provato solo su una Giulia 2.2 diesel.** Soglie, parametri e comandi sono tarati su questa auto.
- **Blocco dell'acceleratore**: è un deterrente, non un antifurto. Il modulo pedale non chiede un abbinamento
  protetto, quindi chi conosce il sistema può sbloccarlo con l'app ufficiale del modulo. Usalo insieme a un antifurto
  vero. Dettagli: [Pedale e luci](docs/funzioni/pedale-e-luci.md#blocco-dellacceleratore).
- **PCB unico**: una scheda che riunisce tutto è in progettazione e non è disponibile. Oggi si monta con le schede
  descritte nella [guida](docs/guida/01-hardware.md).

## Segnalazioni e contributi

Problemi, domande e proposte: usa le [Issues del repository](https://github.com/ludem-ldm/ludem-alfa-can/issues).
Per i problemi di sicurezza vedi [`SECURITY.md`](SECURITY.md).
Per domande e idee c'è anche la sezione **Discussions**. Come aiutare: [`CONTRIBUTING.md`](CONTRIBUTING.md). Cosa cambia a ogni versione: [`CHANGELOG.md`](CHANGELOG.md).

## Licenza

Copyright (C) 2026 LDM. Tutti i diritti riservati.

| Parte | Licenza |
|---|---|
| app, firmware del Ludem Link, guida e immagini | gratuiti per uso personale e non commerciale: vedi [`LICENSE.md`](LICENSE.md) |
| firmware delle schede C1, C2, BH | deriva da BACCAble: licenza BACCAble, **uso commerciale vietato** |

I testi delle licenze di BACCAble e degli altri componenti usati: [`LICENZE-TERZE-PARTI.md`](LICENZE-TERZE-PARTI.md).

## Autore

Ludem Alfa Can l'ho ideato e sviluppato io, **LDM** ([ludem-ldm](https://github.com/ludem-ldm)). Ho realizzato:

- l'app Android e Android Auto, scritta da zero in Kotlin;
- il firmware del Ludem Link (ESP32) e l'integrazione del modulo pedale Pedal Sprint UV e delle luci ZNOOZ Symphony;
- il protocollo tra app, Ludem Link e schede;
- il nuovo firmware della scheda C1 e le modifiche a C2 e BH: collegamento con l'app al posto del menu sul quadro,
  lettura e cancellazione degli errori, modalità Multiecuscan, sonno profondo sul 12 V permanente, codice di sblocco dal
  volante, lettura di carburante e km dal quadro;
- il montaggio hardware, gli schemi, la mappa CAN della Giulia e la guida.

## Basato su e ringraziamenti

- Il firmware delle schede deriva da [BACCAble](https://github.com/gaucho1978/BACCAble) (versione di partenza 3.2.4) di
  Gaucholivido – Tr3ma; canale Telegram: [t.me/baccable](https://t.me/baccable). I crediti e l'avvertenza originali
  sono nel suo repository. La licenza BACCAble ne **vieta l'uso commerciale**.
- La parte SLCAN (USB-CAN) del firmware delle schede viene da [canable-fw](https://github.com/normaldotcom/canable-fw),
  a sua volta derivato da CANtact.
- Il Ludem Link usa la libreria [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) per il Bluetooth.

Alfa Romeo, Giulia, Android Auto, MultiECUScan, Pedal Sprint, ZNOOZ sono marchi dei rispettivi proprietari. Progetto
indipendente, non affiliato.

## Avvertenza

Questo progetto modifica il comportamento delle centraline dell'auto attraverso il bus CAN. Comandi come Dyno,
ESC/TC, freno anteriore e launch disattivano sistemi di sicurezza: sono pensati per la pista. È fornito senza alcuna
garanzia: lo usi a tuo rischio e sotto la tua responsabilità, nel rispetto del codice della strada e delle norme vigenti.
