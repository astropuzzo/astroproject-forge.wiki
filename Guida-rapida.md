# Guida rapida / Quick start

[Italiano](#italiano) · [English](#english)

![Unified application menu](https://raw.githubusercontent.com/astropuzzo/astroproject-forge/master/docs/images/app-menu.png)

## Italiano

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

Gli scatti dopo mezzanotte restano insieme a quelli della sera precedente. Con il valore
consigliato `12`, gli scatti del 24 giugno alle 22:30 e del 25 giugno alle 03:10 sono la
stessa notte: 24 giugno.

## 5. Risolvi gli avvisi

Seleziona un gruppo o un file per aprire l’Inspector. Puoi correggere metadati ambigui o collegare manualmente un Flat Set a un file, più notti o un’intera sessione.

## 6. Esporta

Apri **Esportazione**, scegli una destinazione, seleziona **Crea struttura** e poi **Esporta progetto**. Ripetendo l’esportazione vengono aggiunti soltanto i file nuovi.

## 7. Apri WBPP

Apri **PixInsight WBPP** e premi **Crea e apri in PixInsight**. File, calibrazioni, keyword e cartella risultati vengono caricati in WBPP. Controlla **Calibration**, poi premi **Run**. Il pulsante dell’app non avvia l’elaborazione.

## Serve aiuto?

Apri **Menu → Guida rapida** o **Menu → Segnala un problema**. Non servono termini tecnici: descrivi cosa hai fatto e cosa ti aspettavi.

---

## English

### 1. Add your data

Open **Sources** and choose **+ Folder** or **+ File**. FITS and XISF from any acquisition software are accepted when their headers or paths provide enough metadata.

### 2. Add calibration Masters

Under **Calibration libraries**, connect one or more Dark/Bias folders. The library path is not hard-coded: you can replace it, reorder priorities or use multiple libraries.

### 3. Fill only missing values

Gain, Offset and Setpoint under **Defaults** are fallbacks. Headers remain authoritative. Leave a value empty when you do not want to force it.

### 4. Analyze

Choose **Analyze again**. The project is organized as:

```text
Filter
└── Configuration session
    ├── Observing nights
    ├── Session Flats
    ├── Master Dark
    └── Master Bias
```

Frames captured after midnight stay with the previous evening. With the recommended value
`12`, June 24 at 22:30 and June 25 at 03:10 belong to the same night: June 24.

### 5. Resolve warnings

Select a group or file to open the Inspector. You can correct ambiguous metadata or manually link a Flat Set to one file, multiple nights or a complete session.

### 6. Export

Open **Export**, choose a destination, select **Build structure**, then **Export project**. Repeating the export adds only new files.

### 7. Open WBPP

Open **PixInsight WBPP** and select **Create and open in PixInsight**. Files, calibrations, grouping keywords and output directory are loaded into WBPP. Check **Calibration**, then press **Run**. The app button does not start processing.

### Need help?

Use **Menu → Quick guide** or **Menu → Report a problem**. No technical language is required: describe what you did, what happened and what you expected.
