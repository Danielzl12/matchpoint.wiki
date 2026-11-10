# Backlog del producto — MatchPoint

**Cliente:** Nexo Digital Labs
**Producto:** MatchPoint — plataforma de gestión de torneos, pronósticos y créditos virtuales

Este backlog contiene las 15 historias de usuario (HU01 a HU15) del [Mapa de historias de usuario](Mapa-de-historias-de-usuario), con los mismos identificadores, para mantener la coherencia entre ambos documentos.

## 1. Convenciones

- **Prioridad:** Alta = primera entrega, Media = se hará después.
- **Estado:** Pendiente, En progreso, En revisión o Terminada.
- **Alcance:** las 15 historias se desarrollan en el [Sprint 2](Sprint-2-Backlog); la prioridad solo indica el orden de entrega.
- **Seguimiento:** el avance de cada historia se ve en el [tablero de Trello](https://trello.com/b/LtNyZnp8/matchpoint).

## 2. Resumen

| Entrega | Historias | Prioridad |
|---|---|---|
| Primera entrega | 11 (HU01 a HU11) | Alta |
| Después | 4 (HU12 a HU15) | Media |
| **Total** | **15** | |

## 3. Primera entrega · Prioridad alta

| ID | Historia de usuario | Prioridad | Criterios de aceptación | Responsable | Estado |
|---|---|---|---|---|---|
| HU01 | Como administrador, quiero crear un torneo y registrar sus equipos o jugadores, para organizar la competencia. | Alta | Solo el administrador puede crearlo. No se repiten equipos en un mismo torneo. | Daniel Zuluaga | En revisión |
| HU02 | Como administrador, quiero programar un evento con su hora de cierre y su tipo de pronóstico, para que los usuarios sepan cómo y hasta cuándo participar. | Alta | La hora de cierre es antes del inicio del evento. Las opciones son local, empate o visitante, o elegir al ganador. | Daniel Zuluaga | En revisión |
| HU03 | Como usuario, quiero registrarme en la plataforma, para poder participar. | Alta | No pueden existir dos usuarios con el mismo identificador. | Daniel Zuluaga | En revisión |
| HU04 | Como usuario, quiero iniciar sesión, para ver mi propia información. | Alta | Cada usuario solo ve sus propios datos. | Daniel Zuluaga | En revisión |
| HU05 | Como usuario, quiero ver los torneos y eventos disponibles, para decidir en cuál participar. | Alta | Se ve la hora de cierre y si el evento está abierto o cerrado. | Karla Martín | En revisión |
| HU06 | Como usuario, quiero hacer mi pronóstico antes de la hora de cierre, para participar en el evento. | Alta | No se acepta después del cierre ni sin créditos suficientes. Si doy doble clic, se cobra una sola vez. | Karla Martín | En revisión |
| HU07 | Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. | Alta | Cada asignación queda registrada en el historial del usuario. | Karla Martín | En revisión |
| HU08 | Como usuario, quiero ver mi saldo y mis movimientos, para saber cuántos créditos tengo. | Alta | El saldo coincide con la suma de los movimientos. | Sebastián Barreto | En revisión |
| HU09 | Como usuario, quiero ver mis pronósticos y sus resultados, para saber si gané. | Alta | Cada pronóstico dice si está pendiente, acertado o fallado. | Sebastián Barreto | En revisión |
| HU10 | Como administrador, quiero registrar el resultado oficial de un evento, para definir los ganadores. | Alta | Solo se puede registrar cuando el evento ya cerró. | Sebastián Barreto | En revisión |
| HU11 | Como administrador, quiero repartir los premios de un evento, para darle sus créditos a los ganadores. | Alta | Cada ganador recibe su premio una sola vez, aunque se repita el proceso. | Sebastián Barreto | En revisión |

## 4. Después · Prioridad media

| ID | Historia de usuario | Prioridad | Criterios de aceptación | Responsable | Estado |
|---|---|---|---|---|---|
| HU12 | Como administrador, quiero cancelar un evento, para devolver los créditos a quienes participaron. | Media | A cada usuario se le devuelven los créditos que usó. | Dana Quevedo | En revisión |
| HU13 | Como administrador, quiero corregir un resultado equivocado, para que los premios queden bien. | Media | Se guarda el resultado anterior y se corrigen los premios. | Dana Quevedo | En revisión |
| HU14 | Como administrador, quiero corregir el saldo de un usuario indicando el motivo, para arreglar errores. | Media | El motivo es obligatorio y el movimiento original no se borra. | Dana Quevedo | En revisión |
| HU15 | Como administrador, quiero ver reportes de torneos, participación y saldos, para detectar errores y atender reclamos. | Media | Muestra los usuarios cuyo saldo no cuadra con su historial. | Dana Quevedo | En revisión |

## 5. Fuera del alcance

- Retiro o conversión de créditos virtuales a dinero real.
- Pagos con dinero real.
