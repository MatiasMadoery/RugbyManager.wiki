## Tabla: TABLAPOSICIONES

**Propósito:** Almacena la tabla de posiciones para cada competición.

| Columna             | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                                    |
|---------------------|--------------|----------------|---------------|----------------------------------------------------------------|
| TablaPosicionesId   | INT          | PK             |               | Identificador único de la entrada en la tabla de posiciones.   |
| CompeticionId       | INT          |                | FK            | Identificador de la competición (referencia a COMPETICIONES).  |
| EquipoId            | INT          |                | FK            | Identificador del equipo (referencia a EQUIPOS).               |
| PartidosJugados     | INT          |                |               | Número de partidos jugados por el equipo.                      |
| PartidosGanados     | INT          |                |               | Número de partidos ganados por el equipo.                      |
| PartidosEmpatados   | INT          |                |               | Número de partidos empatados por el equipo.                    |
| PartidosPerdidos    | INT          |                |               | Número de partidos perdidos por el equipo.                     |
| PuntosFavor         | INT          |                |               | Total de puntos anotados por el equipo.                        |
| PuntosContra        | INT          |                |               | Total de puntos recibidos por el equipo.                       |
| DiferenciaPuntos    | INT          |                |               | Diferencia entre puntos a favor y en contra.                   |
| Puntos              | INT          |                |               | Puntos totales del equipo en la tabla de posiciones.           |
