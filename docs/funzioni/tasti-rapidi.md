# Tasti rapidi e funzioni rapide

I **tasti rapidi** sono le tre icone in alto a destra del cruscotto di Android Auto, accanto al **Menu**. Con un tocco
accendono o spengono un comando, eseguono una **funzione rapida** (più comandi insieme, come RACE e LAUNCH) oppure
aprono la schermata **Parametri**.

![Tasti rapidi](../img/tasti-rapidi.webp)

---

## Configurazione

Sul telefono: **Funzioni → Android Auto → Tasti rapidi**.

### Icone sul cruscotto

Tre righe: **Icona 1**, **Icona 2**, **Icona 3** (da sinistra a destra in Android Auto). Toccane una e scegli:

| Scelta | Cosa fa il tasto |
|---|---|
| Nessuna | Il posto resta vuoto. |
| Parametri | Apre la schermata Parametri di Android Auto (i parametri scelti nella scheda Parametri del telefono). |
| una funzione rapida (RACE, LAUNCH o una tua) | Porta più funzioni nello stato scelto; ripremuto le riporta indietro. |
| Dyno, Q4, ESC/TC race, Freno anteriore | Accende o spegne quel solo comando. |

Configurazione di partenza: **RACE · Parametri · LAUNCH**.

La scelta resta nel telefono (fa parte di **Esporta dati**).

### Funzioni rapide

Sotto le icone c'è l'elenco delle funzioni rapide. Ce ne sono due già pronte:

| Funzione rapida | Cosa fa | Simbolo |
|---|---|---|
| **RACE** | Dyno **acceso** · Q4 **spento** (trazione integrale esclusa) | Iniziale veloce (R in corsivo), gialla da accesa |
| **LAUNCH** | Dyno **acceso** · Freno anteriore **acceso** (arma il launch) | bandiera |

Per modificarne una toccala; per crearne una nuova tocca **Nuova funzione rapida**. Nella finestra:

- **Nome**: fino a 12 caratteri.
- **Simbolo**: Bandiera, Fulmine, Foglia, Iniziale (lettera del nome), Iniziale veloce (lettera in corsivo).
- Per ogni comando (Dyno, Q4, ESC/TC race, Freno anteriore): **Invariato**, **Acceso** o **Spento**.
- **Salva** si attiva con un nome e almeno un comando non "Invariato". **Elimina** toglie la funzione (e la
  toglie anche dal tasto che la usava).

Come funziona una funzione rapida:

- alla pressione porta ogni comando scelto nello stato indicato, mandando solo i comandi che servono;
- se è già **attiva** (tutti i comandi sono già nello stato scelto), la pressione li riporta allo stato **opposto**;
- i comandi partono **uno alla volta**: ognuno deve essere confermato dall'auto entro 2 secondi, altrimenti la
  funzione si ferma e Android Auto mostra "… interrotto: …";
- in accensione la Dyno parte prima del freno anteriore (il freno anteriore richiede la Dyno già attiva); in
  spegnimento l'ordine è inverso;
- alla fine compare "RACE attivato" / "RACE disattivato" (con il nome della funzione).

La funzione **RACE** già pronta ha un ruolo in più: quando è attiva il cruscotto di Android Auto passa a
**Ludem Race** in qualunque posizione del manettino (vedi [Android Auto](android-auto.md#ludem-race)). L'app la
riconosce dal suo numero interno, non dal nome: puoi rinominarla o cambiarne i comandi, ma se la elimini e ne crei
un'altra chiamata "RACE", quella nuova non cambia il cruscotto.

Anche la funzione **LAUNCH** conta: il tasto **✕** della schermata LAUNCH cerca una funzione rapida chiamata
esattamente "LAUNCH". Se c'è (e RACE non è attiva) libera i freni anteriori e spegne la Dyno; se l'hai rinominata o
eliminata, ✕ libera solo i freni anteriori.

---

## Stato acceso / spento

Android Auto ridisegna le icone dei tasti in un solo colore e dopo qualche secondo le nasconde (non si può
impedire). Per questo lo stato si legge in due modi:

- **sul tasto**: un tasto acceso ha l'icona "in negativo";
- **nella riga in basso del cruscotto**: un segmento per ogni tasto rapido, nello stesso ordine, con il nome. Acceso
  = segmento pieno: **giallo** per le funzioni con il simbolo "Iniziale veloce" (come RACE), **verde** con il simbolo
  "Foglia", **verde acqua** per Q4 (acceso = trazione integrale attiva), **rosso Alfa** per tutti gli altri; spento =
  grigio. L'ultimo segmento è la mappa del pedale. Il tasto Parametri non ha stato e non compare
  nella riga.

Una funzione rapida è "accesa" quando tutti i suoi comandi sono nello stato scelto.

---

## Perché solo ad auto ferma

I tasti rapidi comandano Dyno, freni anteriori, ESC/TC e trazione integrale: cambiarli in movimento è pericoloso, e
la scheda C1 rifiuta comunque Dyno e freno anteriore con l'auto in moto. Quindi:

- in marcia (da 1 km/h) i tasti diventano **grigi** e non si possono premere; anche nella riga in basso i segmenti
  si sbiadiscono;
- una pressione in marcia viene ignorata senza messaggi;
- il tasto **Parametri** fa eccezione: apre solo una schermata e funziona anche in marcia;
- senza auto collegata (o senza dati dall'auto) i tasti sono **grigi** come in marcia, tranne Parametri; una
  pressione che arriva lo stesso mostra "Auto non collegata";
- se un comando precedente è ancora in corso, la nuova pressione viene ignorata.

> [!WARNING]
> RACE e LAUNCH accendono la Dyno: **ESC, TC e ABS sono spenti**. LAUNCH blocca anche i freni anteriori. Usale solo
> in pista o in aree chiuse al traffico, a tuo rischio. Vedi le [avvertenze dei comandi](impostazioni.md#avvertenze-di-sicurezza).

---

## LAUNCH passo per passo

1. Auto ferma, **Comando Dyno** e **Comando freno anteriore e launch** abilitati in **Sistema → Modulo C1 → Comandi
   abilitati**.
2. Dal cruscotto premi il tasto **LAUNCH**: si accendono la Dyno e poi il freno anteriore. Il launch si arma e
   Android Auto apre da sola la schermata **LAUNCH**.
3. Tieni premuto il freno e dai gas: la barra in basso segue la coppia verso la soglia ("Freno premuto, dai gas ·
   rilascio a … Nm").
4. Alla coppia di soglia (impostazione "Coppia di rilascio launch") la scheda C1 libera i freni anteriori: parte il
   cronometro 0-100.
5. A 100 km/h il cronometro si ferma e mostra il tempo.

Per annullare prima della partenza tocca **✕** nella schermata LAUNCH: libera i freni anteriori e spegne la Dyno; se
la funzione RACE è attiva la Dyno resta accesa. Dettagli della schermata: [Android Auto](android-auto.md#launch).
