## Tabla: SANCIONES

**Propósito:** Registra las sanciones impuestas a los jugadores durante los partidos.

| Columna     | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                                                 |
|-------------|--------------|----------------|---------------|-----------------------------------------------------------------------------|
| SancionId   | INT          | PK             |               | Identificador único de la sanción.                                          |
| JugadorId   | INT          |                | FK            | Identificador del jugador sancionado (referencia a JUGADORES).              |
| PartidoId   | INT          |                | FK            | Identificador del partido donde ocurrió la sanción (referencia a PARTIDOS). |
| Motivo      | VARCHAR      |                |               | Razón de la sanción.                                                        |
