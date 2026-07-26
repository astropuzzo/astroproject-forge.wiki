# Quick start

1. Open **Sources** and add FITS/XISF folders or files.
2. Add one or more Dark/Bias libraries under **Calibration libraries**.
3. Use Gain, Offset and Setpoint defaults only when metadata is missing.
4. Run **Analyze** and review the Filter → Configuration session → Nights/Flats/Dark/Bias tree.
5. Resolve warnings in the Inspector or link a Flat Set manually to selected files, nights or sessions.
6. Open **WBPP** and enter only the Grouping Keyword rows shown by the app, with `Pre = ON` and `Post = OFF`.
7. Export the verified project and load it in PixInsight WeightedBatchPreprocessing.

Frames acquired after midnight remain in the preceding observing night until the configured astronomical-night boundary.

Original image files are never rewritten. Use **Menu → Report a problem** if anything is unclear or incorrect.

