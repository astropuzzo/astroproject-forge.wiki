# Guida rapida

## 1. Aggiungi i dati

Apri **Sorgenti** e usa **+ Cartella** o **+ File**. Sono accettati FITS e XISF provenienti da qualunque software, purché header o percorso contengano informazioni sufficienti.

## 2. Aggiungi i Master

In **Librerie di calibrazione**, collega una o più cartelle Dark/Bias. La libreria non è codificata nel programma: puoi cambiarla, ordinarne la priorità o usarne più di una.

## 3. Imposta solo i valori mancanti

Gain, Offset e Setpoint nei **Valori predefiniti** sono fallback. L’header resta la fonte principale. Lascia vuoto ciò che non vuoi forzare.

## 4. Analizza

Premi **Rianalizza**. La mappa viene organizzata così:

```text
Filtro
└── Sessione di configurazione
    ├── Notti astronomiche
    ├── Flat della sessione
    ├── Master Dark
    └── Master Bias
```

I file dopo mezzanotte restano nella notte precedente fino all’ora configurata in **Notte astronomica**.

## 5. Risolvi gli avvisi

Seleziona un gruppo o un file per aprire l’Inspector. Puoi correggere metadati ambigui o collegare manualmente un Flat Set a un file, più notti o un’intera sessione.

## 6. Controlla WBPP

Apri **WBPP**. Copia in PixInsight soltanto le Grouping Keyword mostrate dall’app, con `Pre = ON` e `Post = OFF`.

## 7. Esporta

Apri **Esporta**, scegli una destinazione e avvia l’operazione. Gli originali non vengono modificati. Il progetto esportato contiene copie organizzate, metadati di gruppo e report di verifica.

## Serve aiuto?

Apri **Menu → Guida rapida** o **Menu → Segnala un problema**. Non servono termini tecnici: descrivi cosa hai fatto e cosa ti aspettavi.

