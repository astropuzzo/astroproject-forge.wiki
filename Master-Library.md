# Master Library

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

