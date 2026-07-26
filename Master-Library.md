# Master Library

[Italiano](#italiano) · [English](#english)

![Camera-first Master Library](https://raw.githubusercontent.com/astropuzzo/astroproject-forge/master/docs/images/master-library-lab.png)

## Italiano

La Master Library è indipendente dal progetto: puoi aprire **Libreria Master** anche senza caricare Light.

Struttura consigliata:

```text
MasterLibrary/
└── Camera-ZWO-ASI2600MC/
    └── Gain-100/
        └── Offset-51/
            └── Temp--10C/
                ├── Dark/
                │   ├── masterDark_300s.xisf
                │   └── masterDark_600s.xisf
                └── Bias/
                    └── masterBias.xisf
```

La camera è il primo livello perché sensori diversi richiedono Master diversi. Header, cartelle e nomi file sono usati come prove; l’header ha priorità.

Con **Libreria Master** puoi:

- scansionare una libreria esistente;
- vedere quali metadati sono certi o mancanti;
- compilare solo i valori che non possono essere dedotti;
- vedere l’anteprima della nuova struttura;
- imprimere i metadati e copiare i Master in una nuova libreria verificata.

Gli originali non vengono riscritti.

---

## English

Master Library is independent from project analysis: you can open **Master Library** without loading any Light frames.

Recommended structure:

```text
MasterLibrary/
└── Camera-ZWO-ASI2600MC/
    └── Gain-100/
        └── Offset-51/
            └── Temp--10C/
                ├── Dark/
                │   ├── masterDark_300s.xisf
                │   └── masterDark_600s.xisf
                └── Bias/
                    └── masterBias.xisf
```

Camera is the first level because different sensors require different Masters. Headers, folders and filenames are treated as evidence; headers have priority.

The Master Library workspace can scan an existing library, identify missing metadata, ask only for values that cannot be inferred, preview a camera-first layout and stamp metadata into verified copies. Originals are never rewritten.
