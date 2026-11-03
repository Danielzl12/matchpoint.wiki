# Mapa de historias de usuario — MatchPoint

**Cliente:** Nexo Digital Labs  
**Producto:** MatchPoint — plataforma de gestión de torneos, pronósticos y créditos virtuales

> Las columnas muestran, en orden, lo que hace cada persona en MatchPoint. Debajo de cada actividad están las historias: arriba las de la primera entrega y abajo las que se harán después.

## 1. Usuarios (personas)

| Persona | Descripción |
|---|---|
| **Usuario** | Se registra, inicia sesión, consulta torneos y eventos, hace pronósticos y revisa su saldo, movimientos y resultados. |
| **Administrador** | Crea torneos y eventos, da créditos iniciales, registra resultados, reparte premios, corrige errores y revisa reportes. |

## 2. Mapa

| ¿Quién? | Usuario | Administrador | Usuario | Administrador | Usuario | Administrador |
|---|---|---|---|---|---|---|
| **¿Qué hace?** | **Entrar** | **Organizar torneos** | **Participar** | **Publicar resultados** | **Consultar** | **Controlar** |
| **Primera entrega** | HU03 Registrarme<br>HU04 Iniciar sesión | HU01 Crear torneo<br>HU02 Programar evento<br>HU07 Dar créditos iniciales | HU05 Ver torneos y eventos<br>HU06 Hacer pronóstico | HU10 Registrar resultado<br>HU11 Repartir premios | HU08 Ver saldo y movimientos<br>HU09 Ver mis pronósticos | |
| **Después** | | HU12 Cancelar evento | | HU13 Corregir resultado | | HU14 Corregir saldo<br>HU15 Revisar reportes |

## 3. Historias por entrega

### Primera entrega · Prioridad alta

| ID | Actividad | Historia |
|---|---|---|
| HU01 | Organizar torneos | **Crear torneo** — Como administrador, quiero crear un torneo y registrar sus equipos o jugadores, para organizar la competencia. |
| HU02 | Organizar torneos | **Programar evento** — Como administrador, quiero programar un evento con su hora de cierre y su tipo de pronóstico, para que los usuarios sepan cómo y hasta cuándo participar. |
| HU03 | Entrar | **Registrarme** — Como usuario, quiero registrarme en la plataforma, para poder participar. |
| HU04 | Entrar | **Iniciar sesión** — Como usuario, quiero iniciar sesión, para ver mi propia información. |
| HU05 | Participar | **Ver torneos y eventos** — Como usuario, quiero ver los torneos y eventos disponibles, para decidir en cuál participar. |
| HU06 | Participar | **Hacer pronóstico** — Como usuario, quiero hacer mi pronóstico antes de la hora de cierre, para participar en el evento. |
| HU07 | Organizar torneos | **Dar créditos iniciales** — Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. |
| HU08 | Consultar | **Ver saldo y movimientos** — Como usuario, quiero ver mi saldo y mis movimientos, para saber cuántos créditos tengo. |
| HU09 | Consultar | **Ver mis pronósticos** — Como usuario, quiero ver mis pronósticos y sus resultados, para saber si gané. |
| HU10 | Publicar resultados | **Registrar resultado** — Como administrador, quiero registrar el resultado oficial de un evento, para definir los ganadores. |
| HU11 | Publicar resultados | **Repartir premios** — Como administrador, quiero repartir los premios de un evento, para darle sus créditos a los ganadores. |

### Después · Prioridad media

| ID | Actividad | Historia |
|---|---|---|
| HU12 | Organizar torneos | **Cancelar evento** — Como administrador, quiero cancelar un evento, para devolver los créditos a quienes participaron. |
| HU13 | Publicar resultados | **Corregir resultado** — Como administrador, quiero corregir un resultado equivocado, para que los premios queden bien. |
| HU14 | Controlar | **Corregir saldo** — Como administrador, quiero corregir el saldo de un usuario indicando el motivo, para arreglar errores. |
| HU15 | Controlar | **Revisar reportes** — Como administrador, quiero ver reportes de torneos, participación y saldos, para detectar errores y atender reclamos. |

## 4. Reglas de negocio que atraviesan el mapa

- Los créditos son exclusivamente virtuales y no monetarios.
- No se aceptan pronósticos después del cierre ni sin créditos suficientes (HU06).
- Un doble clic o un reintento no cobra dos veces ni paga dos veces un premio (HU06, HU11).
- Ningún movimiento se borra: las correcciones quedan registradas con su motivo (HU13, HU14).
- El saldo siempre coincide con la suma de los movimientos (HU08, HU15).
- Cada usuario solo ve sus propios datos (HU04).
