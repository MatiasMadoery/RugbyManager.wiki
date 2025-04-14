## Tabla: ALINEACIONES

**Propósito:** Indica qué jugadores formaron parte de la alineación de cada equipo en un partido.

| Columna      | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                            |
|--------------|--------------|----------------|---------------|--------------------------------------------------------|
| AlineacionId | INT          | PK             |               | Identificador único de la alineación en el partido.    |
| PaartidoId   | INT          |                | FK            | Identificador del partido (referencia a PARTIDOS).     |
| JugadorId    | INT          |                | FK            | Identificador del jugador (referencia a JUGADORES).    |
| EsTitular    | BIT          |                |               | Indica si el jugador fue titular (1) o suplente (0).   |
