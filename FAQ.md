# FAQ e Risoluzione Problemi

## Domande Frequenti

### Il file `Dati.json` viene aggiornato correttamente?
Assicurati che il file `Dati.json` sia inizializzato come lista vuota (`[]`) per permettere l'aggiunta dei nuovi dati.

### La porta seriale non funziona?
Verifica che la porta specificata (es. "COM7") nel codice Python corrisponda a quella utilizzata dal tuo Arduino. Controlla anche il Device Manager (su Windows) o utilizza il comando `ls /dev/tty*` su Linux/Mac.

### La GUI non si aggiorna?
Verifica che il thread per l'acquisizione dei dati stia funzionando correttamente e che la comunicazione seriale non presenti errori.

### Come posso contribuire al progetto?
Consulta la pagina [Gestione del Progetto e Contributi](ProjectManagement.md) per le linee guida e le informazioni utili.

## Risoluzione Problemi Comuni

- **Problemi di Connessione:**  
  Verifica il collegamento del cavo USB e che lo sketch Arduino sia stato caricato correttamente.
- **Errori di Libreria:**  
  Assicurati di aver installato tutte le librerie necessarie (`pyserial`, `dearpygui`, `pytz`).
- **Letture Non Valide dal Sensore:**  
  Controlla che il sensore DHT11 sia correttamente alimentato e connesso al pin corretto.
