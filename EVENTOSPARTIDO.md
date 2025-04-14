## Tabla: EVENTOSPARTIDO

**Propósito:** Registra los eventos específicos que ocurren en cada partido, incluyendo el jugador involucrado.

| Columna        | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                                                |
|----------------|--------------|----------------|---------------|----------------------------------------------------------------------------|
| EventoId       | INT          | PK             |               | Identificador único del evento específico en el partido.                   |
| PartidoId      | INT          |                | FK            | Identificador del partido donde ocurrió el evento (referencia a PARTIDOS). |
| JugadorId      | INT          |                | FK            | Identificador del jugador involucrado (referencia a JUGADORES).            |
| TipoEventoId   | INT          |                | FK            | Identificador del tipo de evento (referencia a EVENTOS).                   |
| TiempoEvento   | VARCHAR      |                |               | Momento en el que ocurrió el evento (ej: "15:30", "minuto 65").            |
| Descripcion    | VARCHAR      |                |               | Descripción adicional del evento (opcional).                               |
