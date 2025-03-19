# Overview

## Introduzione

Il progetto **Termostato con Arduino** ha l’obiettivo di monitorare l’ambiente in tempo reale utilizzando una scheda Arduino per rilevare temperatura e umidità. I dati vengono inviati tramite porta seriale ad un’applicazione desktop sviluppata in Python con **Dear PyGui**. Il sistema gestisce inoltre l’accensione dei LED in base a soglie di temperatura e salva uno storico delle letture in formato JSON.

## Obiettivi

- **Monitoraggio Ambientale:** Rilevazione in tempo reale di temperatura e umidità.
- **Visualizzazione Dati:** Interfaccia grafica per la visualizzazione immediata dei dati e dei grafici di andamento.
- **Gestione LED:** Attivazione di LED (rosso, verde) in base a soglie di temperatura.
- **Storico Dati:** Salvataggio periodico dei dati in un file JSON per analisi successive.
