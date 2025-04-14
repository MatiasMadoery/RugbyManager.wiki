## Tabla: JUGADORES

**Propósito:** Contiene la información de cada jugador.

| Columna           | Tipo de Dato | Clave Primaria | Clave Foránea | Descripción                                                                  |
|-------------------|--------------|----------------|---------------|------------------------------------------------------------------------------|
| JugadorId         | INT          | PK             |               | Identificador único del jugador.                                             |
| EquipoId          | INT          |                | FK            | Identificador del equipo al que pertenece el jugador (referencia a EQUIPOS). |
| Nombre            | VARCHAR      |                |               | Nombre del jugador.                                                          |
| Apellido          | VARCHAR      |                |               | Apellido del jugador.                                                        |
| PosicionId        | INT          |                | FK            | Identificador de la posición del jugador (referencia a POSICIONES).          |
| FechaNacimiento   | DATE         |                |               | Fecha de nacimiento del jugador.                                             |
