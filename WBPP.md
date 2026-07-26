# WBPP

La pagina **WBPP** calcola le Grouping Keyword necessarie dal progetto reale.

- `FLATSET` separa Light dello stesso filtro che usano Flat diversi.
- `DARKSET` compare quando Light equivalenti richiedono Dark diversi.
- `BIASSET` compare quando servono Bias diversi.

In WeightedBatchPreprocessing:

1. attiva **Grouping Keywords**;
2. aggiungi soltanto le righe mostrate dall’app;
3. imposta `Pre = ON`;
4. imposta `Post = OFF`.

Non aggiungere `DATE-OBS`: identifica il singolo frame e può spezzare una notte osservativa. Filtro, binning ed esposizione sono già gestiti da WBPP.

Prima di avviare l’elaborazione, apri **Calibration** in WBPP e controlla che ogni gruppo Light mostri il Flat, Dark e Bias previsti.

