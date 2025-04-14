## Tabla: PARTIDOS

**Propósito:** Registra los detalles de cada partido jugado.

| Columna           | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                                         |
|-------------------|--------------|----------------|---------------|---------------------------------------------------------------------|
| PartidoId         | INT          | PK             |               | Identificador único del partido.                                    |
| HomeTeamId        | INT          |                | FK            | Identificador del equipo local (referencia a EQUIPOS).              |
| AwayTeamId        | INT          |                | FK            | Identificador del equipo visitante (referencia a EQUIPOS).          |
| FechaHora         | DATETIME     |                |               | Fecha y hora del partido.                                           |
| Locacion          | VARCHAR      |                |               | Lugar donde se jugó el partido.                                     |
| HomeScore         | INT          |                |               | Puntuación del equipo local.                                        |
| AwayScore         | INT          |                |               | Puntuación del equipo visitante.                                    |
| EstadoPartidoId   | INT          |                | FK            | Identificador del estado del partido (referencia a ESTADOSPARTIDO). |
