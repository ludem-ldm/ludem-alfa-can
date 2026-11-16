# 6. Primo avvio in auto

**Cosa serve per questo capitolo**

- Sistema montato e collegato (capitolo 2), schede e Ludem Link programmati (capitoli 3 e 4).
- Telefono con l'app installata (capitolo 5) e il **PIN** del Ludem Link.
- Un PC con cavo USB per la seriale del Ludem Link (115200 baud), utile per la diagnosi. Usa un **portatile a
  batteria, non collegato alla rete elettrica**, quando è collegato a schede alimentate dall'auto.
- Auto **ferma**, in un posto sicuro.

Fai i controlli **in quest'ordine**: ognuno usa quello che hai verificato prima.

---

## 6.1 Prima di collegare all'auto

Fai tutti i controlli col tester del capitolo [2.8](02-collegamenti.md#28-controlli-col-tester-prima-di-collegare-allauto).
I più importanti:

1. Lo step-down dà **5,0 V** in uscita.
2. Nessun corto tra 5 V e massa sul cavo a Y, né tra OBD 16 e massa.
3. Ogni coppia CAN arriva alla scheda giusta: **6/14 → C1**, **12/13 → C2**, **3/11 → BH** (H su CAN_H, L su CAN_L).
4. Tra CAN-H e CAN-L di ogni coppia, a sistema staccato, **non** leggi circa 120 Ω (nessuna terminazione inserita;
   la 120 Ω del SN65HVD230 è tolta).
5. Continuità del filo **GPIO4+GPIO5 (ESP32) ↔ DO (C1)**, del filo comune **CK** delle tre schede e della massa dedicata
   C1 ↔ ESP32.
6. Il modulo SN65HVD230 è alimentato a **3,3 V**, non a 5 V.

---

## 6.2 Accensione e collegamento ESP32 ↔ C1

1. Collega il sistema all'auto e **apri l'auto** (il bus CAN si sveglia, e con lui le schede).
2. Collega il PC alla USB della NodeMCU e apri il monitor seriale a 115200 baud.
   (Aprire la seriale può riavviare l'ESP32: va bene, sei ad auto ferma.)
3. Annota il PIN dalla riga `[BLE] PIN app: ...`.
4. Scrivi `GET STATUS`. Deve comparire **`C1=OK`**, per esempio:

   ```
   t=… ZNOOZ=… (…, tentativi …)  PS=… (…, tentativi …)  map=…  amp=…  C1=OK  app=…
   ```

5. Se compare `C1=DISC`, scrivi `GET LINE`. Stampa due righe:

   ```
   LINE GPIO4: alto=… basso=… fronti=…  byte UART in 500ms=… (totale …)
   LINE GPIO5 (TX, pull-up)=…  GPIO4 col pull-up=…
   ```

   | Valore | Cosa indica |
   |---|---|
   | `fronti` e `byte UART in 500ms` maggiori di 0 | la C1 trasmette e il filo funziona |
   | `fronti=0` e nessun byte, `GPIO4 col pull-up=1` | nessun segnale: controlla il filo verso il foro DO, la massa e che la C1 sia alimentata e programmata |
   | `alto=0` (GPIO4 sempre basso) con `GPIO5 (TX, pull-up)=1` | GPIO4 e GPIO5 non sono uniti |
   | `GPIO4 col pull-up=0` | qualcosa tiene la linea a massa (corto o filo sul foro sbagliato) |

---

## 6.3 Abbinamento del telefono

1. Apri l'app e abbina il Ludem Link con il PIN (capitolo 5.3).
2. In **Sistema → Collegamento** controlla:
   - **Ludem Link** collegato;
   - **Auto** "In comunicazione";
   - **Bus CAN** "Attivo" (se resta "Nessun dato": controlla il modulo SN65HVD230, i pin GPIO16/GPIO17 e il collegamento al bus C1).
3. Attiva subito **Sistema → Apertura automatica** (associa Ludem Link e modulo pedale).

---

## 6.4 Luci ambiente (se le hai)

1. In **Sistema → Collegamento** le **Luci ambiente** devono risultare "Collegate".
2. Gira il manettino **DNA** su ogni posizione: il colore delle luci deve cambiare.
3. Regola colori e luminosità in **Funzioni → Luci ambiente**.

Se le luci sono collegate ma non seguono il manettino, il Ludem Link non legge il frame DNA: controlla la 120 Ω del
SN65HVD230 (deve essere tolta) e il collegamento al bus C1.

---

## 6.5 Modulo pedale (se lo hai)

> **Primo avvio col modulo pedale:** appena il Ludem Link aggancia il modulo, l'acceleratore è bloccato finché il
> telefono abbinato non si collega (capitolo [4.5](04-ludem-link.md#45-abbinamento-del-modulo-pedale)). Fai
> l'abbinamento del punto 6.3 prima di provare a partire e annota subito il codice dal volante.

1. In **Sistema → Collegamento** il **Modulo pedale** deve risultare "Collegato" (al primo avvio il Ludem Link si
   abbina da solo, capitolo 4.5).
2. Sulla seriale scrivi `GET PS`: deve dire **pedale sbloccato**, `on=1`, `block=0`.
3. A motore acceso e **auto ferma**, verifica che **l'auto acceleri** normalmente.
4. In **Funzioni → Pedale → Mappa pedale** scegli **Auto (DNA)**: di fabbrica è **Off** e la mappa non segue il
   manettino.
5. Cambia la modalità DNA: la mappa del pedale cambia (la vedi in **Funzioni → Pedale** e in `GET PS`).
6. Prova il blocco: spegni il quadro ad auto ferma, poi riaccendi il quadro col telefono vicino. Il telefono si
   ricollega e il pedale si **sblocca**: controlla di nuovo che l'auto acceleri.
7. Prova il **codice di sblocco dal volante**: annota il codice da **Funzioni → Pedale → Codice di sblocco dal
   volante**, spegni il Bluetooth del telefono, spegni il quadro ad auto ferma (il pedale si blocca), riaccendi il
   quadro e, sempre ad auto ferma, premi in sequenza i tasti del codice sulla leva del cruise control, con al massimo
   3 s tra uno e l'altro. Il quadro lampeggia **due volte** e il pedale si sblocca. Se sbagli, ridigita il codice:
   contano le ultime pressioni. Dopo 20 tentativi sbagliati la leva è ignorata per 10 minuti.
8. Finita la prova, **riaccendi il Bluetooth del telefono**.

Non confondere i lampeggi: all'accensione della C1 (prima installazione o dopo che è rimasta senza corrente) il
quadro può lampeggiare **una volta** per l'immobilizzatore di BACCAble, acceso di fabbrica
(capitolo [3.1](03-firmware-schede.md#immobilizzatore-di-baccable-acceso-di-fabbrica)). Il codice accettato dà
**due** lampeggi.

> **Importante:** l'acceleratore viene bloccato ad auto spenta e sbloccato dal tuo telefono abbinato o dal tuo codice
> personale. Il blocco non scatta mai in marcia.
>
> **È un deterrente, non un antifurto:** il modulo pedale non chiede un abbinamento e chi conosce il sistema può
> sbloccarlo con l'app ufficiale del modulo. Per proteggere davvero l'auto monta un antifurto vero.

### Immobilizzatore di BACCAble

L'immobilizzatore della C1 è acceso di fabbrica: a motore spento, uno strumento di diagnosi esterno che apre una
sessione con l'RF Hub fa partire l'allarme. Prima di una diagnosi a motore spento spegnilo o accendi il motore.
Come si accende e si spegne: [capitolo 3.1](03-firmware-schede.md#immobilizzatore-di-baccable-acceso-di-fabbrica).

---

## 6.6 Dati dall'auto

1. Nella scheda **Parametri** controlla che i valori arrivino e cambino col motore acceso.
2. Confronta **carburante** e **contachilometri** dell'app con quelli del quadro (sono letti dal quadro strumenti).
3. In **Auto → Errori centraline** avvia la ricerca: devono comparire le centraline con i loro errori.

Confronto consigliato (aggiungi questi parametri nella scheda **Parametri**):

| Parametro | Confronta con | Cosa aspettarti |
|---|---|---|
| Velocità | tachimetro del quadro | uguale, a parte i pochi km/h di margine del tachimetro |
| Carburante | livello del quadro | stessa percentuale (è letta dal quadro) |
| Contachilometri | km del quadro | uguale |
| Temperatura acqua | lancetta o valore del quadro | a motore caldo circa 85-95 °C |
| Tensione batteria | tester sulla batteria | stessa tensione: circa 12,5 V a motore spento, 13,8-14,5 V acceso |
| Marcia | cambio | la marcia inserita |

Se un valore resta `--`, quella lettura parte solo a motore acceso: aspetta qualche secondo.

---

## 6.7 Schede C2 e BH

Ogni scheda ha la sua linea: verifica almeno una funzione per ciascuna, **dall'app o da Android Auto**.

**Prova della C2 (da fermo).**

I comandi della C1 si abilitano in **Sistema → Modulo C1 → Comandi abilitati**. Di fabbrica sono tutti spenti
(Comando Dyno, Comando ESC/TC, Comando freno anteriore e launch, Comando Q4). Tieni accesi solo quelli che usi.

1. In **Sistema → Modulo C1 → Comandi abilitati** accendi **Comando ESC/TC**.
2. Auto **ferma**, freno di stazionamento inserito, motore acceso, manettino in Natural o Dynamic.
3. Su Android Auto: **Menu → Comandi → ESC/TC**.
4. Atteso: sul quadro si accende la spia di ESC/controllo di trazione disattivati (e la schermata Race, se hai
   acceso **Funzioni → Pista → Schermata Race sul quadro**).
5. Rimetti tutto a posto: ripeti il comando, gira il manettino o spegni il motore. La spia si spegne.
6. Se non usi il comando, **spegni di nuovo Comando ESC/TC**: abilita anche il tasto **LANE** tenuto premuto 2 s,
   che cambia ESC/TC anche in marcia.

Non partire con ESC e TC spenti: la prova si fa e si chiude da fermo.

**Prova della BH.** Lo **specchietto in retromarcia** (**Funzioni → Comfort**, con procedura guidata): in parcheggio,
con retromarcia e freccia inserite, lo specchietto di quel lato si abbassa nella posizione memorizzata e torna su
quando togli la retromarcia.

Le funzioni che toccano freni, ESC e controllo di trazione in marcia vanno provate **solo in un'area chiusa e
sicura**.

---

## 6.8 Android Auto

1. Installa l'app come spiegato nel capitolo 5.4 (dal PC con adb), se non l'hai già fatto.
2. Collega il telefono all'auto: **Ludem Alfa Can** deve comparire tra le app di Android Auto.
3. Aprila: il cruscotto cambia con la modalità DNA.
4. Controlla che **Menu** e i **tre tasti rapidi** in alto a destra rispondano (ad auto ferma).

Se non compare: scollega e ricollega il telefono (Android Auto rifà l'elenco solo a inizio sessione).

---

## 6.9 Sonno profondo

1. Scendi e **chiudi l'auto**.
2. Il bus CAN si spegne circa 30 s dopo; le schede dormono dopo 60 s di bus muto; il Ludem Link dopo 2 minuti
   (nelle prove: circa 4 minuti dopo la chiusura).
3. Aspetta qualche minuto, poi **riapri l'auto**.
4. Tutto deve ripartire: app collegata, luci, pedale sbloccato, funzioni di C2 e BH.
5. Con la seriale collegata, `GET SLEEP` mostra gli ultimi sonni e la loro durata.

Consumo: lasciando l'auto ferma per 4-5 giorni la batteria scende di circa 6 punti (dall'86 % all'80 % sulla mia
Giulia, calo di tutta l'auto). Per soste di settimane controlla la carica nella home dell'app o usa un
mantenitore. Dettagli nel [capitolo 2.5](02-collegamenti.md#consumo-ad-auto-chiusa).

---

## 6.10 Se qualcosa non va

| Sintomo | Cosa controllare |
|---|---|
| L'app non trova il Ludem Link | auto aperta (ad auto addormentata non si collega), ESP32 alimentato, PIN giusto |
| PIN rifiutato | PIN cambiato con `SET PIN`: rimuovi il vecchio abbinamento dal telefono |
| "Auto: Non risponde" | `GET STATUS` / `GET LINE` (punto 6.2), firmware C1 caricato |
| "Bus CAN: Nessun dato" | SN65HVD230, GPIO16/GPIO17, collegamento al bus C1 |
| Luci collegate ma colore fisso | 120 Ω del SN65HVD230 non tolta |
| Modulo pedale non collegato | modulo collegato a un'altra app; `FORGET PS` e nuovo abbinamento |
| L'auto non accelera | telefono abbinato vicino e app aperta; `GET PS` deve dire sbloccato, `on=1`, `block=0`; prova il codice dal volante (quadro acceso, auto ferma) |
| Non funziona niente (telefono, codice, app) | stacca il Ludem Link dall'alimentazione e riaccendi il modulo pedale con la sua app ufficiale |
| Allarme a motore spento durante una diagnosi | immobilizzatore di BACCAble (capitolo 3.1): spegnilo o accendi il motore prima della diagnosi |
| App non visibile in Android Auto | installata con `adb install` invece che con lo script; ricollega il telefono |

> **DA COMPLETARE:** dove chiedere aiuto o aprire segnalazioni (issue del repository o altro canale).
