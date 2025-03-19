# Installazione e Setup

## Configurazione di Arduino

1. **Collegamento Hardware:**
   - Segui lo schema descritto nella pagina [Hardware](Hardware) per collegare il sensore DHT11 e il LED alla scheda Arduino.

2. **Programmazione:**
   - Apri l'**Arduino IDE**.
   - Inserisci lo sketch Arduino (vedi [Codice Arduino](https://github.com/CristianGamma0/TemperaturaProg/blob/main/Sensore.ino)) che:
     - Legge la temperatura e l'umidità dal sensore.
     - Invia i dati tramite porta seriale.
     - Controlla il LED in base a una soglia predefinita.
   - Carica lo sketch sulla scheda Arduino tramite USB.

## Configurazione dell'Applicazione Python

1. **Installazione delle Librerie:**
   Esegui i seguenti comandi per installare le dipendenze:
   ```bash
   pip install pyserial dearpygui pytz
