# Quick start / Guida rapida

[English](#english) · [Italiano](#italiano)

![AstroProject Forge acquisition dashboard](https://raw.githubusercontent.com/astropuzzo/astroproject-forge/master/docs/images/acquisition-dashboard.png)

## English

1. Open **Sources** and add FITS/XISF folders or files.
2. Add one or more Dark/Bias libraries under **Calibration libraries**.
3. Use Gain, Offset and Setpoint defaults only when metadata is missing.
4. Run **Analyze** and review the Filter → Configuration session → Nights/Flats/Dark/Bias tree.
5. Resolve warnings in the Inspector or link a Flat Set manually to selected files, nights or sessions.
6. Open **WBPP** and enter only the Grouping Keyword rows shown by the app, with `Pre = ON` and `Post = OFF`.
7. Export the verified project and load it in PixInsight WeightedBatchPreprocessing.

Frames acquired after midnight remain in the preceding observing night until the configured astronomical-night boundary.

Original image files are never rewritten. Use **Menu → Report a problem** if anything is unclear or incorrect.

## Italiano

1. Apri **Sorgenti** e aggiungi cartelle o file FITS/XISF.
2. Aggiungi una o più librerie Dark/Bias in **Librerie di calibrazione**.
3. Usa Gain, Offset e Setpoint predefiniti soltanto quando i metadati mancano.
4. Avvia **Rianalizza** e controlla l’albero Filtro → Sessione → Notti/Flat/Dark/Bias.
5. Risolvi gli avvisi nell’Inspector oppure collega manualmente un Flat Set a file, notti o sessioni.
6. Apri **WBPP** e inserisci soltanto le Grouping Keyword mostrate, con `Pre = ON` e `Post = OFF`.
7. Esporta il progetto verificato e caricalo in PixInsight WeightedBatchPreprocessing.

I file dopo mezzanotte restano nella notte osservativa precedente fino al confine configurato. Gli originali non vengono mai riscritti.
