# Novità

## Repository

Dal 16-11-2026 il repository contiene solo la guida e la documentazione: il codice sorgente non è più pubblicato.
App e firmware si scaricano già pronti dalla pagina Releases. La licenza diventa "gratuito per uso personale"
([LICENSE.md](LICENSE.md)); il firmware delle schede resta sotto licenza BACCAble per le parti di BACCAble.

## 0.4.2

Correzioni. App 0.4.2 e firmware delle schede "Ludem 0.4.2"; il Ludem Link resta 0.4.1.

- **Errori centraline**: "Cancella tutti" con l'app appena aperta fa prima la ricerca e poi cancella; se l'auto parte
  durante la ricerca non cancella; senza centraline lo dice ("Nessuna centralina trovata: errori non cancellati").
  Una centralina che rifiuta la cancellazione resta segnalata in arancione, mai in verde, e il riassunto conta quelle
  non cancellate. I pulsanti di cancellazione si accendono con la stessa condizione di auto ferma della scheda C1.
  "Rileggi" rispetta l'impostazione "Lettura errori".
- **Firmware delle schede**: l'app controlla il file anche dal contenuto (sigla della scheda scritta dentro il
  firmware): un file per un'altra scheda viene rifiutato anche se rinominato. La sigla nel nome conta solo come parola
  a sé. Per la C1, a fine scrittura, l'app confronta la versione scritta con quella che la scheda risponde.
- **Versione della C1 nell'app**: Sistema → Modulo C1 → "Firmware della scheda C1" e Sistema → Collegamento → Auto
  mostrano la versione ("Ludem 0.4.2 · base BACCAble 3.2.4").
- **Multiecuscan**: uscendo dalla procedura con l'interfaccia accesa l'app chiede se spegnerla; riaprendola riparte
  dal passo giusto; se la sessione si chiude da sola mostra il motivo e lascia scegliere se riattivarla o chiuderla.
  Risposte delle centraline fino a 2048 byte (le più lunghe danno `BUFFER FULL` invece di arrivare tagliate), errore di
  sequenza segnalato con `<RX ERROR`, dati della connessione precedente scartati quando il PC riapre la porta.

## 0.4.1

Prima versione pubblica di Ludem Alfa Can.

- **App** (telefono e Android Auto): cruscotto per ogni modalità DNA, tasti rapidi RACE e LAUNCH con cronometro
  0-100, parametri dal vivo, pedale e luci ambiente, salute dell'auto, lettura e cancellazione degli errori,
  Multiecuscan, aggiornamento del firmware delle schede dal telefono, esportazione e importazione dei dati.
- **Codice di sblocco dal volante**: 4-6 pressioni sui tasti del cruise control, scelto dall'app al primo
  collegamento; dopo 20 sequenze sbagliate la leva viene ignorata per 10 minuti.
- **Ludem Link 0.4.1** (ESP32): PIN casuale al primo avvio, MAC delle luci impostabile dalla seriale
  (`SET Z MAC`), abbinamento automatico del modulo pedale, versione stampata all'avvio.
- **Schede C1, C2, BH**: firmware derivato da BACCAble 3.2.4, senza menu sul quadro, comandato dall'app.
- **Guida** completa per costruirlo e schemi dei collegamenti.
