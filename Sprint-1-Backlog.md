# Sprint 1 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 3

**Enlace al tablero del Sprint 1:** _(pegar aquí el enlace del tablero de Trello)_

Para el Sprint 1 se priorizaron las historias de la primera entrega que habilitan el resto del flujo: entrar a la plataforma (HU03, HU04), organizar torneos y eventos (HU01, HU02), ver lo disponible (HU05) y dar créditos iniciales (HU07). Las demás historias del [Backlog](Backlog) del producto quedan para sprints posteriores.

## 1. Convenciones

- **Prioridad:** Alta = primera entrega, Media = se hará después.
- **Estimación:** puntos de historia (escala de Fibonacci).
- **Estado:** Por hacer, En progreso, En revisión o Hecho.
- **Responsable:** integrante del equipo a cargo de la historia, según el [Canvas de Equipo](Canvas-de-Equipo).

## 2. Resumen del sprint

| Sprint | Enfoque | Historias | Puntos |
|---|---|---|---|
| Sprint 1 | Entrar, organizar torneos y eventos, ver lo disponible y dar créditos iniciales | 6 (HU01, HU02, HU03, HU04, HU05 y HU07) | 21 |

## 3. Listado de HU del Sprint 1

| ID | Nombre | Historia de usuario | Responsable | Estimación (puntos) |
|---|---|---|---|---|
| HU01 | Crear torneo | Como administrador, quiero crear un torneo y registrar sus equipos o jugadores, para organizar la competencia. | Daniel Zuluaga | 5 |
| HU02 | Programar evento | Como administrador, quiero programar un evento con su hora de cierre y su tipo de pronóstico, para que los usuarios sepan cómo y hasta cuándo participar. | Karla Martín | 5 |
| HU03 | Registrarme | Como usuario, quiero registrarme en la plataforma, para poder participar. | Dana Quevedo | 3 |
| HU04 | Iniciar sesión | Como usuario, quiero iniciar sesión, para ver mi propia información. | Sebastián Barreto | 3 |
| HU05 | Ver torneos y eventos | Como usuario, quiero ver los torneos y eventos disponibles, para decidir en cuál participar. | Dana Quevedo | 2 |
| HU07 | Dar créditos iniciales | Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. | Sebastián Barreto | 3 |
| | | | **Total del sprint** | **21** |

## 4. Tablero del sprint backlog

_Estado inicial del SP1: todas las historias comienzan en Por hacer._

| Por hacer | En progreso | En revisión | Hecho |
|---|---|---|---|
| HU01 Crear torneo · 5 pts · Daniel<br>HU02 Programar evento · 5 pts · Karla<br>HU03 Registrarme · 3 pts · Dana<br>HU04 Iniciar sesión · 3 pts · Sebastián<br>HU05 Ver torneos y eventos · 2 pts · Dana<br>HU07 Dar créditos iniciales · 3 pts · Sebastián | | | |

## 5. Detalle de cada historia de usuario

### HU01 — Crear torneo

| Identificador | HU01 |
|---|---|
| Nombre | Crear torneo |
| Descripción | Como administrador, quiero crear un torneo y registrar sus equipos o jugadores, para organizar la competencia. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Daniel Zuluaga |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador inicia sesión y abre la opción Crear torneo. |
| | 2. Escribe el nombre del torneo. |
| | 3. Agrega los equipos o jugadores participantes. |
| | 4. Oprime Guardar. |
| | 5. El sistema valida (rol administrador y equipos sin repetir) y confirma el registro. |
| Criterios de aceptación | · Solo el administrador puede crear un torneo. |
| | · No se repiten equipos o jugadores en un mismo torneo. |
| | · Al guardar, el torneo y sus equipos quedan registrados y el sistema confirma la operación. |
| | · Si se intenta agregar un equipo repetido, el sistema avisa y no lo agrega. |
| | · Si un usuario que no es administrador intenta crear un torneo, el sistema no se lo permite. |
| Mockups | ![Mockup HU01](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU01.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle, los criterios de aceptación y el mockup son completos. Hace falta especificar qué datos son obligatorios al crear el torneo (además del nombre) y cuántos equipos o jugadores como mínimo debe tener. | Karla Martín |
| Consistente | Es consistente con el backlog: solo el administrador crea torneos y no se repiten equipos en un mismo torneo. No es claro si la repetición se valida por nombre exacto o ignorando mayúsculas. | Karla Martín |
| Negociable | La HU se planteó como una historia necesaria: sin torneos no hay eventos ni pronósticos. | Karla Martín |
| Valiosa | Es valiosa porque permite al administrador organizar la competencia que luego usarán los usuarios. | Karla Martín |
| Estimable | Según la descripción y los criterios se puede estimar el tiempo requerido (5 puntos). | Karla Martín |
| Pequeña | Combina dos acciones (crear el torneo y registrar equipos o jugadores). Podría tardar más de 2 días; se sugiere vigilarla durante el sprint y dividirla si se retrasa. | Karla Martín |
| Comprobable | Es comprobable con casos claros: administrador contra no administrador, equipos repetidos y guardado correcto. Solo falta saber qué mensaje se muestra cuando se repite un equipo. | Karla Martín |

### HU02 — Programar evento

| Identificador | HU02 |
|---|---|
| Nombre | Programar evento |
| Descripción | Como administrador, quiero programar un evento con su hora de cierre y su tipo de pronóstico, para que los usuarios sepan cómo y hasta cuándo participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Karla Martín |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador abre el torneo y elige Programar evento. |
| | 2. Selecciona los equipos o jugadores del evento y la fecha de inicio. |
| | 3. Define la hora de cierre y el tipo de pronóstico. |
| | 4. Oprime Programar. |
| | 5. El sistema valida que el cierre sea anterior al inicio y publica el evento. |
| Criterios de aceptación | · La hora de cierre es antes del inicio del evento. |
| | · Las opciones de pronóstico son local, empate o visitante, o elegir al ganador. |
| | · El evento se asocia a un torneo existente. |
| | · Si la hora de cierre no es anterior al inicio, el sistema no guarda el evento y muestra un mensaje. |
| | · Al guardar, el evento queda visible para los usuarios con su hora de cierre. |
| Mockups | ![Mockup HU02](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU02.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta indicar el formato de fecha y hora, y qué mensaje recibe el administrador cuando la hora de cierre no es anterior al inicio. | Daniel Zuluaga |
| Consistente | Es consistente con el backlog (cierre antes del inicio; tipos de pronóstico local/empate/visitante o ganador). El enunciado no aclara si el tipo de pronóstico se define por evento o por torneo; aquí se asumió por evento. | Daniel Zuluaga |
| Negociable | Es necesaria: los usuarios solo pueden pronosticar sobre eventos programados. | Daniel Zuluaga |
| Valiosa | Es valiosa porque define cómo y hasta cuándo se puede participar. | Daniel Zuluaga |
| Estimable | Se puede estimar con la descripción y los criterios (5 puntos). | Daniel Zuluaga |
| Pequeña | Tiene validaciones de fechas y dos tipos de pronóstico; es de tamaño medio y posiblemente tome más de 2 días. | Daniel Zuluaga |
| Comprobable | Es comprobable: basta crear eventos con cierre válido e inválido y revisar el tipo de pronóstico elegido. Faltaría definir qué ocurre si el cierre es exactamente igual al inicio. | Daniel Zuluaga |

### HU03 — Registrarme

| Identificador | HU03 |
|---|---|
| Nombre | Registrarme |
| Descripción | Como usuario, quiero registrarme en la plataforma, para poder participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Dana Quevedo |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario abre la opción Registrarme. |
| | 2. Diligencia sus datos y el identificador. |
| | 3. Oprime Registrarme. |
| | 4. El sistema verifica que el identificador no exista y crea la cuenta. |
| Criterios de aceptación | · No pueden existir dos usuarios con el mismo identificador. |
| | · Si el identificador ya existe, el sistema muestra un mensaje y no crea la cuenta. |
| | · Al registrarse con éxito, el usuario puede iniciar sesión. |
| Mockups | ![Mockup HU03](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU03.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle, los criterios y el mockup son completos. Hace falta especificar qué es el identificador (correo, usuario u otro) y qué datos pide el registro. | Sebastián Barreto |
| Consistente | Es consistente: el único criterio del backlog es que no existan dos usuarios con el mismo identificador. No es claro qué mensaje debe ver quien intenta registrarse con un identificador ya usado. | Sebastián Barreto |
| Negociable | Se planteó como historia necesaria: sin usuarios no hay participación. | Sebastián Barreto |
| Valiosa | Es valiosa porque permite al usuario entrar a participar en la plataforma. | Sebastián Barreto |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (3 puntos). | Sebastián Barreto |
| Pequeña | Es una HU sencilla, con pocos criterios, y es posible realizarla en menos de 2 días. | Sebastián Barreto |
| Comprobable | Es comprobable con pocos casos: registro nuevo e identificador repetido. Solo falta saber las reglas de la contraseña, si aplican. | Sebastián Barreto |

### HU04 — Iniciar sesión

| Identificador | HU04 |
|---|---|
| Nombre | Iniciar sesión |
| Descripción | Como usuario, quiero iniciar sesión, para ver mi propia información. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Sebastián Barreto |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario abre Iniciar sesión. |
| | 2. Escribe su identificador y contraseña. |
| | 3. Oprime Entrar. |
| | 4. El sistema valida las credenciales y le muestra únicamente su propia información. |
| Criterios de aceptación | · Cada usuario solo ve sus propios datos. |
| | · Con credenciales correctas, el usuario entra a la plataforma. |
| | · Con credenciales incorrectas, el sistema muestra un mensaje y no permite el acceso. |
| Mockups | ![Mockup HU04](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU04.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle y el mockup son completos. Hace falta especificar qué sucede con credenciales incorrectas (mensaje) y si hay opción de cerrar sesión. | Dana Quevedo |
| Consistente | Es consistente con el backlog: cada usuario solo ve sus propios datos. Depende de HU03, y eso debe tenerse en cuenta al ordenar el trabajo del sprint. | Dana Quevedo |
| Negociable | Es necesaria para proteger la información de cada usuario. | Dana Quevedo |
| Valiosa | Es valiosa porque garantiza que el usuario acceda solo a su información. | Dana Quevedo |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (3 puntos). | Dana Quevedo |
| Pequeña | Es una HU corta y es posible realizarla en menos de 2 días. | Dana Quevedo |
| Comprobable | Es comprobable con casos claros: credenciales válidas, inválidas y verificar que no se vean datos de otro usuario. Falta definir si hay límite de intentos fallidos. | Dana Quevedo |

### HU05 — Ver torneos y eventos

| Identificador | HU05 |
|---|---|
| Nombre | Ver torneos y eventos |
| Descripción | Como usuario, quiero ver los torneos y eventos disponibles, para decidir en cuál participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Dana Quevedo |
| Estimación | 2 puntos de historia |
| Paso a paso | 1. El usuario inicia sesión y abre Torneos y eventos. |
| | 2. El sistema lista los torneos con sus eventos. |
| | 3. El usuario revisa la hora de cierre y el estado (abierto o cerrado) para decidir en cuál participar. |
| Criterios de aceptación | · Se ve la hora de cierre y si el evento está abierto o cerrado. |
| | · Se listan los torneos con sus eventos disponibles. |
| | · Cada evento muestra su estado (abierto o cerrado) de forma visible. |
| Mockups | ![Mockup HU05](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU05.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle y el mockup son completos. Hace falta especificar si se muestran los eventos ya cerrados y en qué orden se listan. | Karla Martín |
| Consistente | Es consistente: se ve la hora de cierre y el estado abierto o cerrado del evento. No es claro si un evento cerrado se puede seleccionar para ver su detalle. | Karla Martín |
| Negociable | Es necesaria: el usuario decide aquí en qué evento participar y es la entrada a HU06. | Karla Martín |
| Valiosa | Es valiosa porque le da al usuario la información para decidir. | Karla Martín |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (2 puntos). | Karla Martín |
| Pequeña | Es una HU de consulta, sencilla y con pocos criterios; se puede realizar en menos de 2 días. | Karla Martín |
| Comprobable | Es comprobable con pocos casos: un evento abierto, uno cerrado y la hora de cierre visible. | Karla Martín |

### HU07 — Dar créditos iniciales

| Identificador | HU07 |
|---|---|
| Nombre | Dar créditos iniciales |
| Descripción | Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Sebastián Barreto |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El administrador abre la lista de usuarios. |
| | 2. Selecciona un usuario y oprime Asignar. |
| | 3. Escribe la cantidad de créditos y confirma. |
| | 4. El sistema suma los créditos al saldo y registra el movimiento en el historial. |
| Criterios de aceptación | · Cada asignación de créditos queda registrada en el historial del usuario. |
| | · La asignación queda sumada al saldo del usuario. |
| | · El administrador confirma la operación antes de asignar los créditos. |
| Mockups | ![Mockup HU07](https://github.com/Danielzl12/matchpoint/raw/main/Mockup-HU07.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle y el mockup son completos. Hace falta especificar el monto (fijo o libre), si se puede asignar más de una vez al mismo usuario y si se asigna a uno o a todos los usuarios. | Daniel Zuluaga |
| Consistente | Es consistente con el backlog (cada asignación queda en el historial). No es claro qué pasa con una asignación duplicada por un reintento; la visión del producto pide evitar duplicados. | Daniel Zuluaga |
| Negociable | Es necesaria: sin créditos los usuarios no pueden hacer pronósticos. | Daniel Zuluaga |
| Valiosa | Es valiosa porque habilita la participación de los usuarios. | Daniel Zuluaga |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (3 puntos). | Daniel Zuluaga |
| Pequeña | Es una HU corta, pero debe registrar el movimiento en el historial; se puede realizar en cerca de 2 días. | Daniel Zuluaga |
| Comprobable | Es comprobable: se asigna, se revisa el saldo y el movimiento en el historial. Falta saber qué mensaje se muestra ante un monto inválido (cero o negativo). | Daniel Zuluaga |

## 6. Fuera del Sprint 1

Quedan en el backlog del producto, para sprints posteriores: hacer pronóstico (HU06), ver saldo y movimientos (HU08), ver mis pronósticos (HU09), registrar resultado (HU10), repartir premios (HU11) y las historias de prioridad media (HU12 a HU15).
