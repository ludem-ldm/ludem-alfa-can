# Sicurezza

Ludem Alfa Can lavora sul bus CAN dell'auto e comanda il blocco dell'acceleratore: un difetto può avere
conseguenze sulla sicurezza.

## Segnalare un problema di sicurezza

**Non aprire una Issue pubblica.** Usa la segnalazione privata di GitHub: scheda **Security** del repository →
**Report a vulnerability**. Descrivi il problema, la versione (app, Ludem Link, schede) e come riprodurlo.

Rientrano qui, per esempio:

- modi per sbloccare l'acceleratore senza telefono abbinato né codice personale, oltre a quelli già descritti
  nella guida;
- comandi che il sistema manda all'auto in condizioni non previste (in marcia, a quadro spento);
- accessi al Ludem Link via Bluetooth senza PIN.

## Limiti noti

- Il blocco dell'acceleratore è un **deterrente**, non un antifurto: il modulo pedale non chiede abbinamento e chi
  conosce il sistema può sbloccarlo con l'app ufficiale del modulo. Usalo insieme a un antifurto vero.
- La porta seriale USB dell'ESP32 non è protetta: chi la raggiunge fisicamente può leggere e cambiare il PIN.
  Monta il Ludem Link in un punto non accessibile.
- I comandi Dyno, ESC/TC, freno anteriore e Q4 disattivano sistemi di sicurezza dell'auto: tienili spenti se non
  vai in pista (Sistema → Modulo C1 → Comandi abilitati).
