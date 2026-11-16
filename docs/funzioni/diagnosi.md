# Errori delle centraline: leggi e cancella

Una spia sul quadro, un messaggio strano, un dubbio dopo un lavoro: apri l'app e in **circa 15 secondi** sai quali
centraline hanno errori, quali guasti sono **presenti adesso** e quali sono solo **memorizzati**, con la descrizione
in italiano dei codici più comuni. Puoi cancellarli da una centralina o da tutte insieme: l'app rilegge subito e ti
dice se il guasto è ancora lì. Senza PC e senza un'interfaccia OBD a parte.

<p align="center">
  <img src="../img/errori.webp" width="30%" alt="Elenco delle centraline dopo la lettura">
  <img src="../img/diag-ecu.webp" width="30%" alt="Dettaglio di una centralina con errori">
  <img src="../img/diag-cancella.webp" width="30%" alt="Conferma della cancellazione">
</p>
<p align="center"><em>L'elenco delle centraline, il dettaglio di una centralina e la conferma della cancellazione.</em></p>

---

## In breve

| | |
|---|---|
| **Dove** | Telefono: **Auto** (home) → riga **Errori centraline**. Android Auto: comando **Cancella errori** e **Menu → Avvisi**. |
| **Lettura** | Ricerca delle centraline e dei loro errori, circa 15 s. Rilettura di una sola centralina. |
| **Cancellazione** | Una centralina o tutte, **solo ad auto ferma**, con rilettura di verifica. |
| **Impostazioni** | **Lettura errori** e **Cancellazione errori** in Sistema → Modulo C1 → Comandi abilitati. |
| **Cosa serve** | App collegata e dati dall'auto (quadro acceso). |

---

## Prima di cominciare

Le due funzioni si abilitano in **Sistema → Modulo C1 → Comandi abilitati**
([Impostazioni e comandi](impostazioni.md#comandi-abilitati)):

| Impostazione | Abilita |
|---|---|
| **Lettura errori** | Ricerca e lettura degli errori. |
| **Cancellazione errori** | Cancellazione dal telefono e comando **Cancella errori** in Android Auto. |

Se una è spenta, sotto il pulsante c'è "Disattivata in Sistema → Comandi abilitati". Se la richiesta arriva lo
stesso alla scheda C1, viene rifiutata con "Funzione disabilitata: …".

I pulsanti sono attivi solo quando l'app riceve **dati veri dall'auto**: quadro acceso (o bus sveglio). Con l'auto
addormentata le centraline non rispondono.

---

## Dove si trova

Nella home (**Auto**) la riga **Errori centraline** riassume l'ultima lettura:

| Sottotitolo | Significato |
|---|---|
| "Leggi e cancella gli errori delle centraline" | Nessuna lettura ancora. |
| "Ricerca in corso… N%" / "Cancellazione in corso…" | Operazione in corso. |
| "Nessun errore in N centraline" | Tutto pulito. |
| "N errori in N centraline" | Ci sono errori. |
| "… · N non cancellate" | Aggiunto in coda se una o più centraline hanno rifiutato la cancellazione o non hanno risposto. |

Il pallino è **rosso** se ci sono errori presenti. Se l'ultima lettura ha trovato errori presenti, nella sezione
**Avvisi** della home compare anche "Errori presenti: Motore" (o "Errori presenti in N centraline"), "Dall'ultima
lettura": toccandolo si apre la stessa pagina.

---

## La ricerca delle centraline

Tocca **Leggi errori** (dopo la prima volta diventa **Rileggi tutto**, con "Ultima lettura alle HH:MM").

Come funziona:

1. La scheda C1 chiede gli errori a **ogni indirizzo diagnostico** da `0x01` a `0xEF` (salta `0xBA`, che usa lei).
2. Chi risponde entro 60 ms, anche con un rifiuto, è una centralina: entra nell'elenco con i suoi errori.
3. Dura **circa 15 secondi**. Vedi "Ricerca centraline", "N centraline trovate" e la barra di avanzamento.
   **Interrompi** ferma la ricerca.

Durante la ricerca (e durante ogni lettura o cancellazione) la scheda C1 sospende la lettura dei parametri.

### Perché solo richieste "semplici"

La C1 usa solo i servizi della **sessione di default**: lettura degli errori (`19 02`) e cancellazione (`14 FF FF
FF`). Non apre sessioni diagnostiche, non manda il "tester presente" e non chiede l'accesso di sicurezza. Così:

- non cambia nulla nelle centraline, a parte la cancellazione quando la chiedi tu;
- non fa scattare l'**immobilizzatore** della C1, che reagisce proprio a quelle richieste verso l'RF Hub (la
  centralina della chiave) a motore spento
  ([guida 3.1](../guida/03-firmware-schede.md#immobilizzatore-di-baccable-acceso-di-fabbrica)).

### Quali centraline

La ricerca parte dalla scheda C1, quindi trova le centraline che rispondono sulla **linea C1** (pin 6 e 14 della presa
OBD). Le centraline raggiungibili solo sulle linee C2 o BH non compaiono nell'elenco: per quelle usa
[Multiecuscan](multiecuscan.md), che le raggiunge tutte.

L'app conosce il nome di queste:

| Indirizzo | Nome nell'app |
|---|---|
| `0x10` | Motore |
| `0x18` | Cambio automatico |
| `0x28`, `0x2A` | Freni ABS / ESC (sulla Giulia 2.2 risponde `0x2A`) |
| `0x40` | Body Computer |
| `0x60` | Quadro strumenti |
| `0xC7` | RF Hub (chiavi e pneumatici) |
| `0x01` | AdBlue (SCR) |

Le altre compaiono come "Centralina 0x..". L'elenco tiene al massimo 32 centraline.

---

## L'elenco delle centraline

![Elenco delle centraline dopo la lettura](../img/errori.webp)

In cima le centraline con più errori presenti, poi quelle con più errori, infine quelle senza errori o che non
rispondono. Il colore dice lo stato:

| Colore | Sottotitolo |
|---|---|
| **Rosso** | "N errori · N presenti": almeno un guasto attivo adesso. |
| **Arancione** | "1 errore memorizzato", "N errori memorizzati". |
| **Verde** | "Nessun errore". |
| **Grigio** | "Non risponde", "Lettura rifiutata: …". |

Una centralina che **non ha cancellato** non è mai verde: è **arancione** (rossa se ha errori presenti) con
"Cancellazione rifiutata: …" o "Cancellazione senza risposta" (vedi [Dopo la cancellazione](#dopo-la-cancellazione)).

Se nessuna centralina risponde: "Nessuna centralina ha risposto."

---

## Il dettaglio di una centralina

![Dettaglio di una centralina con errori](../img/diag-ecu.webp)

Tocca una centralina. In alto il nome e "Indirizzo diagnostico 0x..", poi l'elenco **Errori · N** (al massimo 63 per
centralina). Ogni riga ha il codice, la descrizione e lo stato.

### Come si legge un codice

Esempio: **P0401-11**.

| Parte | Significato |
|---|---|
| **P** | Il gruppo: **P** motore e cambio, **C** telaio (freni, sospensioni, sterzo), **B** carrozzeria (comfort, luci, airbag, abitacolo), **U** comunicazione tra centraline. |
| **0401** | Il guasto. Con la seconda cifra **1** o **3** (P1…, P3…) è un codice specifico del costruttore; **U0…** è un codice di comunicazione generico. |
| **-11** | Il **tipo di guasto**: distingue guasti diversi con lo stesso codice (per esempio circuito interrotto o in corto). Non compare se è 00. |

La **descrizione in italiano** c'è per oltre 100 codici comuni sulla Giulia 2.2 diesel (aria e sovralimentazione,
carburante, iniettori, EGR, DPF, AdBlue, olio, comunicazione, sensori delle ruote…). Per gli altri l'app dice almeno
il gruppo, per esempio "Motore: controllo emissioni", "Telaio: freni, sospensioni o sterzo", "Comunicazione tra
centraline".

### Lo stato

| Stato | Colore | Significato |
|---|---|---|
| **Presente** | rosso | Guasto attivo adesso. |
| **Memorizzato** | arancione | Rilevato e confermato in passato. |
| **In verifica** | grigio | Rilevato una volta, la centralina lo sta controllando. |
| **Registrato** | grigio | Comparso dall'ultima cancellazione, non confermato. |

L'app mostra solo gli errori con un guasto vero. Alcune centraline mandano tutto il loro catalogo di codici con lo
stato "test non completato": quelli non compaiono. Se una centralina non accetta questa richiesta, la C1 riprova
chiedendo solo gli errori presenti o confermati.

---

## Rileggere

| Pulsante | Dove | Cosa fa |
|---|---|---|
| **Rileggi tutto** | elenco | Rifà la ricerca completa (circa 15 s): l'elenco riparte da zero. |
| **Rileggi** | dettaglio | Rilegge solo quella centralina. Aspetta fino a 1 s, fino a 6 s se la centralina risponde "attendi". |

Entrambi richiedono **Lettura errori** attiva: se è spenta il pulsante è disattivato e dice "Disattivata in Sistema →
Comandi abilitati".

Si fa un'operazione alla volta: mentre una è in corso gli altri pulsanti sono spenti.

---

## Cancellare

![Conferma della cancellazione](../img/diag-cancella.webp)

### Condizioni

- **Cancellazione errori** attiva nelle impostazioni.
- **Auto ferma**: la scheda C1 la accetta solo con l'auto ferma da circa un secondo. Altrimenti: "Ferma l'auto per
  questo comando". L'app usa la stessa condizione che le manda la C1: in marcia il pulsante dice "Solo ad auto ferma"
  ed è spento, e si abilita circa **1 secondo dopo l'arresto**.
- Meglio **motore spento e quadro acceso**: alcune centraline rifiutano la cancellazione a motore acceso.

### Una centralina

Nel dettaglio tocca **Cancella errori** → conferma "Cancella gli errori di questa centralina e li rilegge per
verificare." → **Cancella**.

### Tutte le centraline

Nell'elenco tocca **Cancella tutti gli errori** → conferma "Cancella gli errori di tutte le centraline e li rilegge per
verificare. Gli errori dei guasti ancora presenti torneranno." → **Cancella**.

Cosa succede:

1. La C1 cancella gli errori di ogni centralina trovata nell'**ultima ricerca**, una alla volta.
   **Prima fa la ricerca** (circa 15 s in più: vedi "Ricerca centraline") quando l'elenco dell'app è vuoto (per
   esempio con l'app appena aperta, il sottotitolo dice "Cerca le centraline, poi cancella e rilegge") o quando la sua
   ultima ricerca non è valida (mai fatta, interrotta o senza centraline). Finita la ricerca ricontrolla le
   condizioni: se nel frattempo l'auto è partita la cancellazione non avviene ("Ferma l'auto per questo comando"); se
   la ricerca non ha trovato centraline compare "Nessuna centralina trovata: errori non cancellati", come messaggio e
   come notifica (in Android Auto come avviso).
2. Subito dopo ogni cancellazione **rilegge** quella centralina.
3. Chiede anche a **C2 e BH** di cancellare sulle loro linee, con il metodo originale di BACCAble: una richiesta di
   cancellazione a tutti gli indirizzi, senza esito per le singole centraline.
4. Alla fine: "Errori cancellati", come messaggio e come notifica.

Vedi "Cancellazione errori", il nome della centralina in lavoro e la barra di avanzamento; **Interrompi** ferma tutto.

### Dopo la cancellazione

![Dopo la cancellazione: un errore ancora presente](../img/diag-dopo.webp)

Nel dettaglio della centralina compare l'esito:

| Esito | Significato |
|---|---|
| **Errori cancellati** — "La rilettura non trova più errori" | Tutto pulito. |
| **Errori cancellati** — "N errori ancora presenti: il guasto è attivo" | La centralina ha cancellato, ma il guasto c'è ancora e l'errore è tornato subito. |
| **Cancellazione rifiutata** — motivo | La centralina ha detto no (vedi sotto). In arancione. |
| **Cancellazione senza risposta** — "La centralina non ha risposto: riprova a quadro acceso" | Nessuna risposta. In arancione. |

Nell'elenco, una centralina non cancellata è **arancione** (rossa se ha errori presenti) con il sottotitolo
"Cancellazione rifiutata: <motivo>" o "Cancellazione senza risposta"; il riassunto nella home aggiunge "· N non
cancellate". Se di quella centralina è arrivato solo l'esito della cancellazione, senza una lettura, nel dettaglio
compare "Errori non ancora letti: tocca Rileggi."

> [!TIP]
> Un errore che **torna subito** dopo la cancellazione indica un guasto **ancora presente**: cancellarlo non serve,
> va cercata la causa. Gli errori solo memorizzati, invece, di solito spariscono.

### Motivi di rifiuto

Quando una centralina rifiuta, l'app traduce il motivo:

| Messaggio | Codice | Cosa fare |
|---|---|---|
| funzione non supportata dalla centralina | `0x11` | Quella centralina non lo permette. |
| richiesta non accettata dalla centralina | `0x12`, `0x31` | Quella centralina non lo permette. |
| richiesta non valida | `0x13` | — |
| centralina occupata, riprova | `0x21` | Riprova dopo qualche secondo. |
| condizioni non adatte (spegni il motore, quadro acceso) | `0x22` | Spegni il motore, lascia il quadro acceso, riprova. |
| accesso negato | `0x33` | Serve un accesso protetto che l'app non usa: prova con Multiecuscan. |
| errore interno della centralina | `0x72` | — |
| non permesso in questa modalità | `0x7E`, `0x7F` | Serve una sessione diagnostica che l'app non apre: prova con Multiecuscan. |
| rifiutata (codice 0x..) | altri | — |

---

## In Android Auto

In auto non si leggono gli errori (la lettura parte dal telefono), ma si vedono e si cancellano:

- **Menu → Avvisi**: le centraline con errori, una per riga ("N errori · N presenti" o "N errori memorizzati").
  Senza niente da segnalare: "Nessun avviso né errore", oppure "Nessun avviso · errori non ancora letti (dal
  telefono)".
- **Menu → Comandi → Cancella errori** (se "Cancellazione errori" è attiva): chiede conferma ("Confermi il comando
  "Cancella errori"?", **Conferma** / **Annulla**) e fa la stessa cosa di **Cancella tutti gli errori**. Durante la
  cancellazione sotto la casella compare **ATTIVO**; alla fine l'avviso "Errori cancellati" (o "Nessuna centralina
  trovata: errori non cancellati" se la ricerca fatta prima non trova nessuno). In marcia viene rifiutato con "Ferma
  l'auto per questo comando".

Dettagli: [Android Auto → Menu](android-auto.md#menu).

---

## Il legame con la Salute dell'auto

Ogni lettura finisce nello **storico** della [Salute dell'auto](salute.md#storico) (elenco **Errori visti**: da quando,
in quanti giorni, quante volte è tornato dopo una cancellazione). L'analisi segnala:

- **Errore presente: …** — presente nell'ultima lettura;
- **Errore ricorrente: …** — ricomparso più di 10 minuti dopo una cancellazione.

Un errore che torna dopo ogni cancellazione è il segnale più utile da portare in officina.

---

## Quando NON cancellare

- **Prima di andare in officina**: i codici memorizzati aiutano a capire un guasto. Annotali (o lasciali) prima di
  cancellare.
- **Con una spia di sicurezza accesa** (airbag, freni, ABS/ESC, sterzo): cancellare non ripara nulla e nasconde il
  segnale finché il guasto non si ripresenta.
- **Prima di una revisione**: sulla centralina motore la cancellazione azzera anche i test antinquinamento, che
  l'auto rifà solo guidando.
- **Per "spegnere" un errore presente**: torna subito, finché il guasto resta.

---

## Limiti

- La ricerca trova solo le centraline che rispondono sulla **linea C1**. Per le altre: [Multiecuscan](multiecuscan.md).
- La cancellazione su **C2 e BH** è "alla cieca": parte, ma l'app non sa quali centraline l'hanno accettata.
- Al massimo **32 centraline** e **63 errori** per centralina.
- Solo lettura e cancellazione: niente parametri della centralina, attivazioni o configurazioni (per quelle,
  Multiecuscan).
- Durante una sessione [Multiecuscan](multiecuscan.md) lettura e cancellazione sono rifiutate ("Non disponibile con
  Multiecuscan attivo").
