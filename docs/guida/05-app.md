# 5. App Ludem Alfa Can

**Cosa serve per questo capitolo**

- L'APK `ludem-alfa-can-<versione>.apk` dalla pagina **Releases** (punto 5.1).
- Un telefono **Android 12 o più recente** con Bluetooth LE.
- **adb** (pacchetto *Android SDK Platform-Tools* di Google) e il **debug USB o wireless** attivo sul telefono.
- Il **PIN** del Ludem Link (capitolo 4.4).
- Per Android Auto: un PC con adb (punto 5.4).

---

## 5.1 Scaricare l'APK

Nella pagina [**Releases**](https://github.com/ludem-ldm/ludem-alfa-can/releases/latest) scarica
`ludem-alfa-can-<versione>.apk` (es. `ludem-alfa-can-0.4.2.apk`). Puoi controllarlo con il file `SHA256SUMS` della
stessa pagina:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

L'app non è sul Play Store. Se pensi di usarla anche in **Android Auto**, salta il punto 5.2 e installala subito con la
procedura del punto 5.4: un'app installata in un altro modo non compare in auto.

---

## 5.2 Installare sul telefono (solo telefono)

Dalla cartella in cui hai scaricato l'APK:

```bash
adb devices -l
adb install -r ludem-alfa-can-<versione>.apk
```

Così l'app funziona sul telefono, ma **non compare in Android Auto**. Se ti serve anche in auto, installala invece con
la procedura del capitolo 5.4.

---

## 5.3 Primo collegamento con il PIN

1. Apri l'auto (il Ludem Link deve essere sveglio) e tieni il telefono vicino.
2. Apri l'app e concedi i permessi richiesti: dispositivi nelle vicinanze (Bluetooth) e, da Android 13, notifiche.
3. L'app cerca il Ludem Link. Quando Android chiede il PIN, inserisci quello letto sulla seriale (capitolo 4.4).
4. Controlla in **Sistema → Collegamento**:
   - **Ludem Link**: "Connesso";
   - **Auto**: "In comunicazione";
   - **Bus CAN**: "Attivo";
   - **Luci ambiente** e **Modulo pedale**: "Collegate" / "Collegato" (se li hai).

Per abbinare un altro Ludem Link: **Sistema → Collegamento → Dimentica Ludem Link**. Al prossimo avvio l'app lo cerca di nuovo e
chiede il PIN.

Se hai cambiato il PIN con `SET PIN`, rimuovi anche l'abbinamento di "Ludem Link" dalle impostazioni Bluetooth del
telefono.

### Apertura automatica

**Sistema → Apertura automatica → Attiva apertura automatica** (con l'auto aperta). Associa al telefono il Ludem Link
e, se il Ludem Link lo ha già agganciato, il modulo pedale:

- quando arrivi in auto l'app si avvia da sola in sottofondo (compare la sua notifica, la schermata non si apre) e si
  collega;
- si chiude quando ti allontani dall'auto senza Android Auto; a fine Android Auto si chiude comunque, anche senza
  apertura automatica;
- serve al **pedale**: è il telefono che lo sblocca, anche se il Ludem Link non risponde.

Se la disattivi dovrai aprire l'app a mano: finché non lo fai, il pedale resta bloccato (resta lo sblocco con il
codice dal volante, vedi [Pedale e luci](../funzioni/pedale-e-luci.md#codice-di-sblocco-dal-volante)).

Al primo collegamento l'app sceglie anche un **codice di sblocco dal volante** casuale: annotalo da **Funzioni →
Pedale → Codice di sblocco dal volante**.

---

## 5.4 Android Auto: far comparire l'app in auto

L'app non è sul Play Store. Android Auto mostra le app di navigazione **solo se l'installazione è partita dal Play
Store**: se installi l'APK nel modo normale (tocco sul file, oppure `adb install`) l'app funziona sul telefono ma
in auto **non compare**. L'opzione "Origini sconosciute" delle impostazioni sviluppatore di Android Auto non basta.

La soluzione: installare l'APK **dall'installer di sistema del telefono, comandato dal PC con adb**, dichiarando il
Play Store come installatore. Si fa una volta sola per ogni aggiornamento e si conferma sul telefono.

### Cosa serve

- Un PC (Windows, macOS o Linux) con **adb**: il pacchetto *Android SDK Platform-Tools* di Google, da scaricare e
  scompattare.
- Il telefono con le **Opzioni sviluppatore** attive (Impostazioni → Info telefono → tocca 7 volte "Numero build")
  e il **Debug USB** acceso (Impostazioni → Opzioni sviluppatore).
- L'APK: `ludem-alfa-can-<versione>.apk` (es. `ludem-alfa-can-0.4.2.apk`) dalla pagina **Releases**.

### Passo 1 · Collega il telefono al PC

1. Collega il telefono col cavo USB e, sul telefono, consenti il debug quando lo chiede.
2. Sul PC, dalla cartella di platform-tools:

   ```bash
   adb devices
   ```

   Il telefono deve comparire come `device` (se è `unauthorized`, conferma la richiesta sul telefono).

### Passo 2 · Copia l'APK sul telefono

```bash
adb shell mkdir -p /sdcard/Download/ludem
adb push ludem-alfa-can-<versione>.apk /sdcard/Download/ludem/ludem.apk
```

### Passo 3 · Fai partire l'installazione dal telefono

Apri la shell del telefono (i comandi seguenti si scrivono **dentro** la shell, quindi sono uguali su Windows,
macOS e Linux):

```bash
adb shell
```

Registra il file e leggi il suo numero:

```sh
content call --uri content://media --method scan_file --arg /sdcard/Download/ludem/ludem.apk
content query --uri content://media/external/file --projection _id --where "_data LIKE '%/ludem/ludem.apk'"
```

La seconda riga risponde qualcosa come `Row: 0 _id=1234`. Usa quel numero al posto di `1234`:

```sh
am start -a android.intent.action.INSTALL_PACKAGE -d content://media/external/file/1234 -t application/vnd.android.package-archive --grant-read-uri-permission --es android.intent.extra.INSTALLER_PACKAGE_NAME com.android.vending --ez android.intent.extra.NOT_UNKNOWN_SOURCE true
```

Sul telefono compare **"Vuoi installare questa app?"** (o "aggiornare"): conferma.

### Passo 4 · Controlla che sia installata nel modo giusto

Sempre nella shell del telefono:

```sh
dumpsys package com.leonardo.ludemalfacan | grep -E "versionName|initiatingPackageName"
```

Deve comparire `initiatingPackageName=com.google.android.packageinstaller`. Se compare `com.android.shell`, l'app
è stata installata con `adb install`: Android Auto non la mostrerà, rifai il passo 3. Esci con `exit` e cancella il
file copiato:

```bash
adb shell rm -r /sdcard/Download/ludem
```

**Su Linux e macOS** i passi 2-4 li fa da solo lo script `sideload_aa.sh` della pagina **Releases**. Serve l'Android SDK completo: lo script usa
`adb` da `platform-tools` e `aapt2` da `build-tools` dentro `$ANDROID_HOME` (se non è impostata, `~/Android/Sdk`). Su
macOS l'SDK di Android Studio di solito è in `~/Library/Android/sdk`:

```bash
export ANDROID_HOME=~/Library/Android/sdk     # solo su macOS, se non è già impostata
bash sideload_aa.sh /percorso/ludem-alfa-can-<versione>.apk
```

Se hai solo i *Platform-Tools* (senza `build-tools`) lo script non funziona: usa i passi manuali qui sopra.

### Passo 5 · Prima di andare in auto

1. Apri l'app sul **telefono** e concedi i permessi (Bluetooth e, da Android 13, notifiche).
2. Abbinala al Ludem Link con il PIN (punto 5.3).
3. Se vuoi l'**apertura automatica**, attivala quando in **Sistema → Collegamento** il **Modulo pedale** risulta
   "Collegato" (se non hai il modulo pedale, attivala quando vuoi): così associa insieme Ludem Link e modulo pedale. Se
   dopo l'attivazione la riga dice "Solo Ludem Link", disattiva e riattiva l'apertura automatica con il modulo pedale
   collegato.

### Passo 6 · In auto

1. Collega il telefono all'auto (cavo o Android Auto senza fili).
2. Nel menu delle app di Android Auto compare **Ludem Alfa Can**. Se non c'è:
   - Android Auto rifà l'elenco delle app solo **all'inizio di una sessione**: scollega il telefono e ricollegalo;
   - nelle impostazioni di Android Auto sul telefono, **Personalizza launcher**: controlla che l'app sia spuntata.
3. Aprila: con l'auto e il Ludem Link collegati vedi il cruscotto della modalità DNA. Con la **manopola**: un colpo
   in su o una rotazione mostra il Menu e i tasti rapidi in alto a destra, la pressione li apre. Tutte le schermate:
   [funzioni su Android Auto](../funzioni/android-auto.md).

L'app di Android Auto non sostituisce il navigatore: Maps o Waze restano nella loro schermata.

### Aggiornamenti

- Si installano **allo stesso modo** (passi 2-4), sopra la versione presente: i dati restano.
- L'installer **non abbassa la versione**: se sul telefono c'è un numero di versione più alto, rifiuta.
- Un APK firmato con un'altra chiave non si installa sopra: bisogna disinstallare e i dati si perdono. Prima salvali
  con **Sistema → Dati dell'app → Esporta dati** e poi reimportali con **Importa dati** (salva il diario della Salute
  e le preferenze; non salva l'abbinamento Bluetooth né l'apertura automatica).

### Se l'app non compare in Android Auto

- Rifai il controllo del passo 4: l'installatore deve essere `com.google.android.packageinstaller`.
- Scollega e ricollega il telefono all'auto (l'elenco si aggiorna solo a inizio sessione).
- Dopo un aggiornamento di Android Auto, guarda nel logcat le righe `CAR.VALIDATOR`
  (`adb logcat | grep CAR.VALIDATOR`): dicono perché un'app viene scartata.

Il metodo è stato provato con Android Auto 17.7.

---

## 5.5 Modalità demo

Per provare l'app **senza auto e senza Ludem Link**:

1. **Sistema → Sviluppo → Modalità demo**.
2. L'app genera dati simulati: giro di guida ogni 80 s, cambio di modalità DNA, rigenerazione del DPF, parametri,
   comandi, luci e pedale che rispondono, errori finti delle centraline. I km del quadro partono da 48.250.
3. Sotto l'interruttore della demo:
   - **Auto ferma**: motore al minimo e velocità a 0, i tasti rapidi di Android Auto sono sempre attivi;
   - **Quadro spento**: auto appena chiusa e ancora sveglia (motore e quadro spenti);
   - **DNA**: modalità che cambia da sola (Ciclo) oppure fissa su N, A o D.

La demo funziona anche in Android Auto. Il diario della Salute della demo è separato da quello vero e non finisce
nell'esportazione dei dati.

---

## 5.6 Dove trovare le funzioni

| Dove | Cosa |
|---|---|
| **Auto** | home: stato del collegamento, auto con la modalità DNA, batteria, km, salute, pedale, luci, avvisi; Salute, Olio, Pneumatici, Errori centraline; **Officina** (Multiecuscan, Firmware schede, Registro eventi) |
| **Parametri** | fino a 8 valori letti dall'auto |
| **Funzioni** | Guida, Pista, Comfort (con le procedure guidate), **Pedale**, **Luci ambiente**, tasti rapidi di Android Auto, AdBlue |
| **Sistema** | collegamento, apertura automatica, **Modulo C1** (comandi abilitati, impostazioni avanzate, ricarica elenco parametri), dati dell'app, demo |
| **Android Auto** | cruscotto per modalità DNA, tre tasti rapidi, Menu → Comandi, Funzioni, Pneumatici, Avvisi; schermate Parametri e LAUNCH |

I comandi verso l'auto (Dyno, ESC/TC, freno anteriore e launch, Q4…) si usano da **Android Auto**; i tasti rapidi
funzionano **solo ad auto ferma**.

La descrizione completa di ogni funzione, con le avvertenze di sicurezza dei comandi, è in
**[Funzioni dell'app](../funzioni/README.md)**.

---

## Licenza

L'app è gratuita per uso personale: vedi [`LICENSE.md`](../../LICENSE.md).
