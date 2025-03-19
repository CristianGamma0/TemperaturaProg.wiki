# Overview

## Introduzione

Il progetto **Termostato con Arduino** ha l’obiettivo di monitorare l’ambiente in tempo reale tramite una scheda Arduino, che rileva temperatura e umidità da un sensore DHT11. I dati vengono inviati tramite porta seriale a un’applicazione desktop sviluppata in Python con **Dear PyGui**. Il sistema gestisce inoltre un LED indicatore in base ad una soglia di temperatura e archivia lo storico delle letture in formato JSON.

## Obiettivi

- **Monitoraggio Ambientale:** Rilevazione in tempo reale di temperatura e umidità.
- **Visualizzazione Dati:** Interfaccia grafica per la visualizzazione immediata dei dati e dei grafici di andamento.
- **Gestione LED:** Accensione del LED (rosso) se la temperatura supera una soglia definita.
- **Storico Dati:** Salvataggio periodico dei dati in un file JSON per analisi successive.
