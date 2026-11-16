# L'app sul telefono

L'app sul telefono serve **prima di partire e dopo aver parcheggiato**: stato dell'auto, pedale, luci, impostazioni,
salute, diagnosi. Il cruscotto dal vivo e i comandi verso l'auto (Dyno, ESC/TC, launch…) sono in
[Android Auto](android-auto.md).

Installazione e primo collegamento: [Guida, capitolo 5](../guida/05-app.md).

---

## Le quattro schede

| Scheda | Cosa contiene |
|---|---|
| **Auto** | La home: stato, auto, numeri, pedale e luci, avvisi, Salute, Olio, Pneumatici, Errori centraline, Officina. |
| **Parametri** | Fino a 8 valori del motore letti dal vivo. |
| **Funzioni** | Guida, Pista, Comfort, Pedale, Luci ambiente, tasti rapidi di Android Auto, AdBlue. |
| **Sistema** | Collegamento, apertura automatica, modulo C1, dati dell'app, demo, versione. |

- Si passa da una scheda all'altra con la **barra in basso** o scorrendo col dito a destra e sinistra.
- La barra si nasconde quando scorri la pagina verso il basso e torna scorrendo verso l'alto.
- **Indietro** da un'altra scheda torna ad Auto; dalla home chiede **"Chiudere l'app?"**: si ferma il collegamento e
  sparisce la notifica (con Android Auto aperto il collegamento resta per l'auto).
- Le sottopagine si aprono a tutto schermo. **Indietro** torna alla pagina da cui sei arrivato: dal dettaglio di una
  centralina a Errori centraline, da Storico o da un intervento alla Salute, dalle altre sottopagine alla scheda.
- Nelle procedure a passi (Multiecuscan, Firmware schede, ACC, HAS, specchietto) **Indietro** torna al passo
  precedente; dal primo passo esce (ACC, HAS e specchietto tornano al loro gruppo, Guida o Comfort). **✕** in alto
  chiude la procedura.

---

## Auto (home)

![Home](../img/home.webp)

Dall'alto verso il basso:

### Stato del collegamento

A sinistra il **logo animato** dice lo stato del collegamento:

| Logo | Significato |
|---|---|
| grigio | Collegamento spento, Bluetooth spento o permessi mancanti. |
| onde rosse che si accendono una dopo l'altra | Ricerca, connessione o richiesta del PIN in corso. |
| auto grigia, onde rosse che "respirano" | Ludem Link collegato, ma dall'auto non arrivano dati. |
| tutto rosso, onda esterna che respira | Collegata e con dati. |

A destra due righe:

| Riga in alto | Riga sotto | Quando |
|---|---|---|
| **Spenta**, **Quadro acceso** o **Motore acceso** | "Collegata" | Ludem Link collegato e dati dall'auto. |
| **Non risponde** | "ultimo dato HH:mm" (o "nessun dato ancora") | Ludem Link collegato, ma l'auto non manda dati. |
| **Ricerca…**, **Connessione…**, **Bluetooth spento**, **Scollegata** | "ultimo dato HH:mm" (o "nessun dato ancora") | Collegamento non pronto. |
| **Inserisci il PIN** | "Ludem Link" | Primo abbinamento in corso. |
| **Permessi mancanti** | "Bluetooth" | Permesso Bluetooth non concesso. |

L'ora dell'ultimo dato ha anche il giorno se non è di oggi.

### L'auto

- L'immagine dell'auto con il bagliore della **modalità DNA** attuale (o dell'ultima vista, più tenue ad auto
  spenta). Con la funzione rapida RACE attiva diventa la versione Race.
- Sotto, il **nome dell'auto**: toccalo per cambiarlo (fino a 24 caratteri).
- L'etichetta colorata della **modalità DNA** (tenue se è l'ultima letta).

### I tre numeri

| Numero | Cosa mostra | Tocco |
|---|---|---|
| **Batteria** | Carica in % (o tensione in V); ad auto spenta l'ultima letta. Letta solo con l'app in primo piano. | — |
| **km** | Km dell'auto: "km" se letti dal quadro, "km stimati" se scritti a mano, "km da scrivere" se mancano. | apre la Salute |
| **Salute** | "OK", oppure quante cose sono "da controllare" (in arancione o rosso). | apre la Salute |

### Pedale e luci

Due tasti rotondi:

- **Pedale**: un tocco **blocca o sblocca** il pedale. Verde acqua = sbloccato, con sotto la risposta in uso
  ("Eco", "Comfort +25%", "originale"…); rosso = "Bloccato". Grigio, con sotto "Pedale", se il Ludem Link non è
  collegato.
- **Luci**: apre la pagina [Luci ambiente](pedale-e-luci.md#luci-ambiente). Giallo se le luci sono collegate.

### Avvisi

Compare solo se c'è qualcosa di attivo: pressione olio, launch armato, rigenerazione DPF, errori presenti, funzioni
accese. Elenco completo in [Notifiche e avvisi](notifiche.md#avvisi-nella-home-e-in-android-auto). L'avviso degli
errori si tocca per aprire Errori centraline.

### Salute, Olio, Pneumatici, Errori centraline

| Riga | Sottotitolo | Apre |
|---|---|---|
| **Salute** | Il problema più importante o la prossima scadenza | [Salute dell'auto](salute.md) |
| **Olio** | "Pressione nella norma", "Pressione sotto la norma", "Pressione bassa", "Riferimento in apprendimento" | [Olio](#olio) |
| **Pneumatici** | "Tutte a posto", "Ant. dx 2,1 bar", "N gomme basse", "In attesa dei sensori" | [Pneumatici](#pneumatici) |
| **Errori centraline** | Risultato dell'ultima lettura, con "· N non cancellate" se una cancellazione non è riuscita | [Errori centraline](#errori-centraline) |

Il pallino colorato di ogni riga segue lo stato:

| Riga | Verde acqua | Giallo / arancione | Rosso | Grigio |
|---|---|---|---|---|
| **Salute** | niente da controllare | arancione: qualcosa da controllare | problema grave o scadenza superata | — |
| **Olio** | nella norma o in apprendimento | giallo: sotto la norma | pressione bassa | — |
| **Pneumatici** | tutte a posto | arancione: gomma bassa | gomma molto bassa | nessun dato dai sensori |
| **Errori centraline** | nessun errore presente (o errori non ancora letti) | — | errori presenti | — |

### Officina

| Riga | Apre |
|---|---|
| **Multiecuscan** | [Interfaccia per Multiecuscan](#multiecuscan) |
| **Firmware schede** | [Aggiornamento del firmware di C1, C2 o BH](#firmware-schede) |
| **Registro eventi** | [Registro eventi](#registro-eventi) |

---

## Parametri

![Parametri](../img/parametri.webp)

- In alto: quanti parametri sono in lettura ("3 di 8").
- Ogni riga: pallino colorato, nome e **valore dal vivo**. Colori secondo le soglie del motore: verde nella norma,
  azzurro motore freddo, giallo attenzione, rosso fuori specifica. Pallino **grigio** per i parametri senza soglie o
  ancora senza valore.
- **✕** a destra toglie il parametro.
- **Aggiungi parametro** apre la ricerca per nome ("olio", "turbo", "DPF"…): tocca un parametro per aggiungerlo o
  toglierlo, **Fatto** per chiudere. Al massimo **8**; oltre compare "Limite raggiunto".
- L'elenco dei parametri disponibili arriva quando l'auto è collegata e dipende da **Tabella parametri** (Benzina o
  Diesel) in Sistema → Modulo C1 → Avanzate.
- Le letture partono **a motore acceso** (o entro 39 secondi dallo spegnimento).
- La scheda C1 legge al massimo 8 parametri alla volta. I posti vanno in quest'ordine:
  1. olio (pressione, temperatura, livello, qualità: sempre controllati);
  2. letture di servizio: avanzamento della rigenerazione (durante la rigenerazione), carica della batteria e km
     (nel primo minuto di motore acceso), batteria e km della home (con l'app in primo piano sulla home);
  3. i valori del cruscotto di Android Auto per la modalità DNA attuale;
  4. i tuoi parametri.

  Se i posti finiscono, alcuni dei tuoi restano senza valore. Con la schermata **Parametri** di Android Auto aperta,
  i tuoi passano subito dopo l'olio.
- Gli stessi parametri si vedono in Android Auto con il tasto rapido **Parametri**.

---

## Funzioni

![Funzioni](../img/funzioni.webp)

| Sezione | Righe |
|---|---|
| **Auto** | **Guida**, **Pista**, **Comfort**: quante funzioni sono attive e quante impostazioni ci sono. |
| **Pedale e luci** | **Pedale** (stato del modulo pedale e del blocco) e **Luci ambiente** (collegate e luminosità). |
| **Android Auto** | **Tasti rapidi** (quali sono) e l'interruttore **AdBlue**. |

- **AdBlue** (Funzioni → Android Auto → AdBlue): "La mia auto ha il serbatoio AdBlue": accendilo se ce l'hai, e il
  cruscotto Advanced Efficiency mostra il livello dell'AdBlue. Questa scelta è salvata nel telefono, non nella scheda C1.
- **Tasti rapidi**: vedi [Tasti rapidi](tasti-rapidi.md).
- **Pedale** (Funzioni → Pedale) e **Luci ambiente** (Funzioni → Luci ambiente): vedi [Pedale e luci](pedale-e-luci.md).

### Guida, Pista, Comfort

![Funzioni → Guida](../img/guida.webp)

Ogni pagina elenca le impostazioni del gruppo: interruttori, scelte (si apre l'elenco delle opzioni con la spiegazione
di ognuna) e numeri (pulsanti − e +). Nomi, valori ed effetti: [Impostazioni e comandi](impostazioni.md).

Le modifiche si salvano nella scheda C1 3 secondi dopo l'ultimo cambio. Senza auto collegata: "In attesa dell'auto".

Alcune righe non sono semplici interruttori ma aprono una procedura:

| Riga | Gruppo | Apre |
|---|---|---|
| ACC con i tasti del cruise | Guida | Procedura guidata ACC |
| ACC autostart | Guida | Con l'ACC dai tasti del cruise attivo: la procedura ACC direttamente alla ripartenza in coda. Con l'ACC spento la riga dice "Richiede l'ACC dai tasti del cruise" e apre la procedura ACC dall'inizio. |
| HAS con il tasto LANE | Guida | Procedura guidata HAS |
| Chiudi finestrini alla chiusura / Apri finestrini all'apertura | Comfort | Pagina dei finestrini |
| Specchietto in retromarcia | Comfort | Procedura guidata dello specchietto |
| I km lampeggiano? / Lampeggio dei km nascosto | Comfort | Pagina del lampeggio dei km |

### Procedure guidate

Le funzioni con prerequisiti si attivano con una procedura a schermate: in alto **✕** per chiudere e l'avanzamento
("2 di 5"). I requisiti si confermano toccandoli uno per uno; i controlli automatici (auto collegata, quadro acceso…)
si spuntano da soli.

**ACC con i tasti del cruise** (5 passi)

1. Introduzione: il tasto CC accende e spegne l'ACC, RES cambia la distanza.
2. **Requisiti** da confermare: cambio automatico; radar frontale funzionante (presente, firmware idoneo,
   allineato); allineamento proxi fatto con Multiecuscan (Adaptive Cruise Control abilitato, Cruise Control normale
   disabilitato). Pulsante **Apri Multiecuscan**.
3. **Attiva**: la scheda C1 inizia a tradurre i tasti del cruise in quelli dell'ACC.
4. **Prova** su strada, in sicurezza: CC deve far comparire l'ACC sul quadro, RES deve cambiare la distanza. Se non
   compare, la procedura elenca le cause probabili (radar, allineamento proxi, cambio) e permette di disattivare.
5. **Ripartenza in coda**: Spenta, con RES o con + (vedi "ACC autostart" in [Impostazioni](impostazioni.md#guida)).
   Di serie, dopo circa 5 secondi fermo dietro un'altra auto l'ACC si disinserisce; con questa opzione resta inserito
   e riparte. Prova RES, e se non riparte usa +.

Con la funzione già attiva la procedura si apre su un riepilogo con **Ripartenza in coda**, **Disattiva** e **Rifai la
procedura**. Nota dell'app: disattivando la funzione, il cruise torna normale solo rifacendo l'allineamento proxi con
il Cruise Control.

**HAS con il tasto LANE** (5 passi)

1. Introduzione: l'Highway Assist (mantiene corsia, velocità e distanza) si accende con un doppio clic sul tasto
   LANE della leva sinistra.
2. **Anno modello**: l'HAS richiede una Giulia MY20 o successiva. Prosegui se la tua lo è, oppure se hai montato
   i componenti delle versioni più recenti (telecamera, servosterzo, volante).
3. **Requisiti**: ACC funzionante; telecamera anteriore con firmware idoneo; sensori tattili sul volante (o bypass);
   servosterzo con firmware A420; navigatore abilitato su proxi; HAS abilitato con allineamento proxi (Multiecuscan:
   byte 166, bit 2).
4. **Attiva**.
5. **Prova** in autostrada con l'ACC acceso: doppio clic su LANE, sul quadro deve comparire l'HAS. Se non compare,
   la procedura elenca cosa controllare e permette di disattivare.

Con la funzione già attiva la procedura si apre su un riepilogo con **Chiudi**, **Disattiva** e **Rifai la procedura**.

**Specchietto in retromarcia**

In parcheggio, con retromarcia e freccia inserite, lo specchietto di quel lato si abbassa per farti vedere il cerchio
posteriore vicino al marciapiede. Torna su 10 secondi dopo aver tolto la retromarcia, subito in P o spegnendo.

1. Introduzione (serve un paio di minuti, in auto, da fermo; funziona solo con specchietti dotati di sensori di
   posizione).
2. **Prima di cominciare**: quadro acceso (non serve il motore), fermo in P. Controlli automatici: app collegata,
   quadro acceso, auto ferma.
3. **Regola gli specchietti**: abbassa **entrambi** finché vedi il cerchio posteriore e il bordo del marciapiede.
4. **Memorizza la posizione**: l'auto registra la posizione attuale (non toccare gli specchietti). Resta salvata anche
   spegnendo.
5. **Rimetti gli specchietti come prima**, nella posizione di guida.
6. **Prova**: piede sul freno, retromarcia, freccia: lo specchietto di quel lato deve abbassarsi entro un paio di
   secondi; rimettendo in P torna su.

Se non si muove, probabilmente gli specchietti non hanno i sensori di posizione: disattiva la funzione. Se si fossero
comportati in modo strano, staccare e riattaccare il negativo della batteria riporta tutto come prima. Con la funzione
attiva la pagina offre **Memorizza una nuova posizione** e **Disattiva la funzione**.

**Finestrini con il telecomando**

Una pagina per **Chiudi i finestrini** e una per **Apri i finestrini**: spiega a cosa servono, mostra le tre scelte
(spenta, Modo 1, Modo 2) con le pressioni del telecomando illustrate, e le istruzioni ("Scendi e chiudi le portiere",
"Premi il tasto … del telecomando"). Modi e avvertenze: [Impostazioni → Comfort](impostazioni.md#comfort).

**I km lampeggiano?**

Il quadro fa lampeggiare i km quando le centraline segnalano un allineamento proxi incompleto (dopo il cambio di una
centralina o una modifica con Multiecuscan non completata). **Ferma il lampeggio** lo nasconde: l'auto funziona come
prima e nessuna configurazione cambia. Resta attivo anche spegnendo l'auto, finché non tocchi **Ripristina il
lampeggio** (per esempio dopo un allineamento proxi completo): se il disallineamento c'è ancora, i km tornano a
lampeggiare.

---

## Olio

Si apre dalla home, riga **Olio**. Pagina "Pressione olio — Riferimento personale al minimo".

- Quattro fasce di temperatura dell'olio: **70–80**, **80–90**, **90–100**, **100–110 °C**. Per ognuna: il
  riferimento imparato (bar), "In apprendimento · N%" oppure "Non ancora imparato".
- L'app impara la pressione al minimo con olio caldo (70–110 °C): circa 5 minuti di minimo per ogni fascia, a motore
  acceso da almeno 2 minuti, auto ferma, giri tra 600 e 1000 stabili da 5 secondi. Se poi il minimo cala di **0,4 bar o più** arriva l'avviso "Pressione olio in
  calo": il difetto della pompa dell'olio peggiora piano e senza spie.
- **Azzera riferimento** (con conferma): da usare dopo un cambio olio o una riparazione. L'app lo reimpara nei minuti
  successivi. Registrando nella Salute un **nuovo** intervento di cambio olio fatto negli ultimi 3 giorni, l'azzeramento
  è automatico (modificare un intervento già salvato non lo azzera).

Soglie della pressione e notifiche: [Notifiche → Pressione olio](notifiche.md#pressione-olio).

---

## Pneumatici

![Pneumatici](../img/pneumatici.webp)

Si apre dalla home, riga **Pneumatici**.

- L'auto vista dall'alto con un riquadro per ogni ruota: pressione (bar) e temperatura (°C). Il riquadro si colora
  di giallo o rosso se la pressione è bassa, e anche la ruota del disegno.
- Sotto: "Pressioni regolari", "Controllare pressione pneumatici" oppure "Nessun dato dai sensori".
- Elenco delle quattro gomme con pressione, temperatura e pressione consigliata.
- Pressioni consigliate: **anteriori 2,5 bar**, **posteriori 2,7 bar**, a gomme fredde. **Giallo** sotto di 0,3 bar
  (o se lo segnala l'auto), **rosso** sotto di 0,5 bar.
- I sensori trasmettono solo dopo qualche minuto di marcia.

> **Limite attuale:** la lettura delle pressioni dalla scheda C1 è ancora in sviluppo: finché non arrivano dati,
> l'app lo dice nella pagina. Le pressioni consigliate (2,5 bar davanti, 2,7 bar dietro) sono fisse nell'app.

---

## Errori centraline

![Errori centraline](../img/errori.webp)

Si apre dalla home, riga **Errori centraline**. **Leggi errori** cerca le centraline e ne legge gli errori in circa
15 secondi, con descrizione in italiano e stato (Presente, Memorizzato, In verifica, Registrato). Si cancellano gli
errori di una centralina o di tutte, **solo ad auto ferma**, con rilettura di verifica; con l'app appena aperta
"Cancella tutti" fa prima la ricerca. Le centraline che rifiutano la cancellazione restano segnalate in arancione.

Tutto nel dettaglio: [Errori delle centraline: leggi e cancella](diagnosi.md).

---

## Multiecuscan

![Multiecuscan](../img/officina.webp)

Si apre dalla home, **Officina → Multiecuscan**. La scheda C1 diventa un'**interfaccia ELM327** sulla sua USB-C per
Multiecuscan sul PC e raggiunge le centraline di **tutte e tre le linee**. Una procedura guidata in 6 passi ti porta
dal collegamento del PC alla chiusura della sessione; durante la sessione le funzioni dell'auto sono sospese.

Tutto nel dettaglio: [Multiecuscan dalla scheda C1](multiecuscan.md).

---

## Firmware schede

![Aggiornamento firmware](../img/firmware.webp)

Si apre dalla home, **Officina → Firmware schede**. Aggiorna il firmware di **C1, C2 o BH** dal telefono con un **cavo
OTG**: scegli la scheda e il file `.elf`, metti la scheda in DFU col tasto BOOT, l'app scrive, verifica e la fa
ripartire. Prima di scrivere controlla il file anche **dal contenuto**: un firmware per un'altra scheda viene
rifiutato anche se rinominato. Impostazioni e statistiche restano.

Tutto nel dettaglio: [Firmware delle schede dal telefono](firmware-schede.md).

---

## Registro eventi

![Registro eventi](../img/registro.webp)

Si apre dalla home, **Officina → Registro eventi**: comandi, impostazioni cambiate, avvisi, collegamento ed eventi
del Ludem Link (collegamento di luci e modulo pedale, riavvii), con l'ora, i più recenti in alto. L'app ne mostra
gli ultimi 200.

Lo stesso registro è scritto anche su file, nella cartella dell'app sulla memoria del telefono
(`Android/data/<app>/files/log/ludem.log`, circa 1 MB, più il precedente `ludem.1.log`): utile per capire a
posteriori cosa è successo in auto.

---

## Sistema

![Sistema](../img/sistema.webp)

### Collegamento

| Riga | Stati |
|---|---|
| **Ludem Link** | Spento, Ricerca Ludem Link…, Connessione…, Pairing — inserisci il PIN, Connesso, Bluetooth spento, Permessi Bluetooth mancanti |
| **Auto** | "In comunicazione · firmware Ludem 0.4.2" quando la scheda C1 si è presentata all'app (dopo il collegamento) con la sua versione; con un firmware della C1 precedente alla 0.4.2 "In comunicazione · Ludem Alfa Can"; "In comunicazione" prima, "Non risponde" se la scheda C1 non risponde |
| **Bus CAN** | "Attivo" o "Nessun dato" |
| **Luci ambiente** | "Collegate" o "Non collegate" |
| **Modulo pedale** | "Collegato" o "Non collegato" |

Le ultime tre compaiono quando il Ludem Link è collegato. **Dimentica Ludem Link** (con conferma) toglie
l'abbinamento: al prossimo avvio l'app cerca di nuovo il dispositivo e chiede il PIN.

### Apertura automatica

**Attiva apertura automatica** (con l'auto aperta) associa al telefono il **Ludem Link** e, se il Ludem Link ha già
agganciato il modulo pedale almeno una volta, anche il **modulo pedale**. Android mostra una finestra di conferma per
ciascuno. Non c'è un pulsante separato per il modulo pedale: si associa solo qui.

- Quando arrivi in auto l'app **si avvia da sola in sottofondo**: compare la sua notifica e si collega al Ludem Link,
  senza aprire la schermata.
- **Si chiude** a fine Android Auto, oppure quando ti allontani dall'auto senza Android Auto attivo.
- Serve al **pedale**: è il telefono che lo sblocca, anche se il Ludem Link non risponde.
- Dopo l'attivazione la riga dice **"Ludem Link e modulo pedale"** oppure **"Solo Ludem Link"**. Con "Solo Ludem Link",
  quando in Sistema → Collegamento il **Modulo pedale** risulta "Collegato", tocca **Disattiva apertura automatica** e
  poi di nuovo **Attiva apertura automatica**: questa volta associa anche il modulo pedale.
- **Disattiva apertura automatica** (con conferma): dovrai aprire l'app a mano, e finché non lo fai il pedale resta
  bloccato (resta lo sblocco con il [codice dal volante](pedale-e-luci.md#codice-di-sblocco-dal-volante)).

### Modulo C1

- **Firmware della scheda C1**: la versione che la C1 manda all'app, per esempio "Ludem 0.4.2 · base BACCAble 3.2.4"
  (con un firmware precedente alla 0.4.2 la sua sigla così com'è, per esempio "BACCABLE V.3.2.4"); "In attesa
  dell'auto" finché la C1 non si presenta.
- **Comandi abilitati** e **Avanzate**: vedi [Impostazioni e comandi](impostazioni.md#comandi-abilitati).
- **Ricarica elenco parametri**: riscarica i nomi dei parametri ("N parametri disponibili").

### Dati dell'app

| Riga | Cosa fa |
|---|---|
| **Esporta dati** | Salva in un file (`Ludem Alfa Can <data>.json`) diario e storico della Salute e le preferenze: tasti e funzioni rapide, parametri scelti, nome dell'auto, AdBlue, indirizzo del modulo pedale visto dal Ludem Link, ultima modalità DNA, ultima carica della batteria e ora dell'ultimo dato, valori imparati guidando (riferimento della pressione olio, autonomia, fondo scala dei valori). |
| **Importa dati** | Sceglie un file di backup, mostra data, versione, numero di interventi e giorni di storico, e chiede conferma. **Sostituisce** i dati attuali e **riavvia l'app**. **Solo ad auto ferma.** |

Il file **non** contiene l'abbinamento col Ludem Link né l'apertura automatica: su un'altra installazione vanno
rifatti. Non contiene nemmeno le impostazioni della scheda C1 (stanno nella scheda) né i dati della demo.

Serve per esempio a passare a un'installazione firmata con un'altra chiave (vedi
[Guida, capitolo 5.4 · Aggiornamenti](../guida/05-app.md#aggiornamenti)).

### Sviluppo: modalità demo

| Interruttore | Effetto |
|---|---|
| **Modalità demo** | Dati simulati al posto del Ludem Link: giro di guida, cambi di modalità DNA, rigenerazione del DPF, parametri, comandi, luci e pedale che rispondono, errori finti delle centraline. |
| **Auto ferma** | Motore al minimo e velocità 0: i tasti rapidi di Android Auto sono sempre attivi. |
| **Quadro spento** | Auto appena chiusa e ancora sveglia: motore spento, quadro spento. |
| **DNA** | Ciclo (cambia da sola), N, A o D fissa. |

Nella demo i km del quadro partono da 48.250 e salgono di 1 km al minuto.

La demo funziona anche in Android Auto. Il diario della Salute della demo è separato da quello vero e non finisce
nell'esportazione.

### Informazioni

Nome dell'app e versione (con "debug" per la build di prova).

---

## Permessi

| Permesso | Perché |
|---|---|
| **Dispositivi nelle vicinanze** (Bluetooth) | Indispensabile: collegamento al Ludem Link e, in emergenza, al modulo pedale. |
| **Notifiche** | Facoltativo: senza, le [notifiche](notifiche.md) non compaiono. |
| **Accesso USB** | Chiesto solo durante l'aggiornamento del firmware. |

Il collegamento resta attivo anche con l'app in secondo piano o lo schermo spento, grazie alla notifica fissa: titolo
"Ludem Alfa Can", sotto lo stato del collegamento e il pulsante **Esci**. Nelle impostazioni di Android la trovi nel
canale **Collegamento auto** (vedi [Notifiche](notifiche.md#notifica-del-collegamento)).
