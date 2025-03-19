# Software

## Linguaggi e Librerie

- **Arduino IDE:** Per scrivere e caricare lo sketch sulla scheda Arduino.
- **Python 3.x:** Per lo sviluppo dell’applicazione desktop.
- **Librerie Python:**
  - `pySerial` – Comunicazione seriale con Arduino.
  - `Dear PyGui` – Creazione dell'interfaccia grafica.
  - `pytz` – Gestione dei fusi orari.
  - `json` – Gestione dei dati in formato JSON.

## Architettura del Sistema

Il sistema è diviso in due parti principali:

1. **Codice Arduino:**  
   - Legge la temperatura e l’umidità dal sensore DHT11.
   - Invia i dati tramite la porta seriale in formato "temperatura;umidità".
   - Controlla due LED (connessi al pin 3 attraverso il relè) in base alla soglia di temperatura.

2. **Applicazione Python:**  
   - Riceve i dati dalla porta seriale.
   - Aggiorna in tempo reale una GUI per visualizzare i dati e un grafico.
   - Salva lo storico dei dati in un file JSON per ulteriori analisi.
