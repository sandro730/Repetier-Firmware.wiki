Calibrazione End-Stop

| Comando    | Descrizione                                                      |
| ---------- | ---------------------------------------------------------------- |
| M322 S3    | Reimposta la matrice di livello automatico in modo permanente    |
| G33 R0     | Elimina mappa di distorsione                                     |
| G28        | Home                                                             |
| G131       | Rimuovi qualsiasi offset estrusore                               |
| G1 Z20     | Posiziona i carrelli in prossimità delle lunghezza del riscontro |
| M99 X0     |                                                                  |
| M99 Y0     |                                                                  |
| M99 Z0     | Toglie corrente al motore. Regola i cursori usando un bastoncino |
| G132 S1    | Misura gli offset dei finecorsa della torre e negozi             |
| M320 S2    | Attiva il livellamento automatico in modo permanente             |
| G32 S2     | 3 misure, fissa la rotazione del letto e ripostiglio             |
| G33 S2     | 3 misure, fissa la distorsione del letto e del ripostiglio       |
| M323 S1 P1 | Abilita la correzione della distorsione in modo permanente       |


File GCode

```
M322 S3	     ; Reimposta la matrice di livello automatico in modo permanente
G33 R0	     ; Elimina mappa di distorsione
G28	     ; Home
G131	     ; Rimuovi qualsiasi offset estrusore
G1 Z20	     ; Posiziona i carrelli in prossimità delle lunghezza del riscontro
@pause Preparati per X
M99 X0 S10
@pause Fatto X
@pause Preparati per Y
M99 Y0 S10
@pause Fatto Y
@pause Preparati per Z
M99 Z0	S10  ; Toglie corrente al motore. Regola i cursori usando un bastoncino
@pause Fatto Z
G132 S1	     ; Misura gli offset dei finecorsa della torre e negozi
M320 S2      ; Attiva il livellamento automatico in modo permanente
G32 S2       ; 3 misure, fissa la rotazione del letto e ripostiglio
G33 S2       ; fissa la distorsione del letto e del ripostiglio
M323 S1 P1   ; Abilita la correzione della distorsione in modo permanente
G1 X0 Y0 Z10
```

