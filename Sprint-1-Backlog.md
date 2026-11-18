# Sprint 1 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 3

**Enlace al tablero del Sprint 1:** https://trello.com/b/LtNyZnp8/matchpoint

El Sprint 1 reúne las 15 historias del [Backlog](Backlog) (HU01 a HU15): entrar a la plataforma (HU03, HU04), organizar torneos y eventos (HU01, HU02, HU12), participar (HU05, HU06, HU07), consultar (HU08, HU09), publicar resultados y premios (HU10, HU11, HU13) y controlar (HU14, HU15). Cada persona trabajó en sus propios archivos para evitar conflictos al unir el código.

## 1. Convenciones

- **Prioridad:** Alta = primera entrega, Media = se hará después.
- **Estimación:** puntos de historia (escala de Fibonacci).
- **Estado:** Por hacer, En progreso, En revisión o Hecho.
- **Responsable:** integrante del equipo a cargo de la historia, según el [Canvas de Equipo](Canvas-de-Equipo).

## 2. Resumen del sprint

| Sprint | Enfoque | Historias | Puntos |
|---|---|---|---|
| Sprint 1 | Construcción de las 15 historias del Product Backlog | 15 (HU01 a HU15) | 63 |

## 3. Listado de HU del Sprint 1

| ID | Nombre | Historia de usuario | Responsable | Estimación (puntos) |
|---|---|---|---|---|
| HU01 | Crear torneo | Como administrador, quiero crear un torneo y registrar sus equipos o jugadores, para organizar la competencia. | Daniel Zuluaga | 5 |
| HU02 | Programar evento | Como administrador, quiero programar un evento con su hora de cierre y su tipo de pronóstico, para que los usuarios sepan cómo y hasta cuándo participar. | Daniel Zuluaga | 5 |
| HU03 | Registrarme | Como usuario, quiero registrarme en la plataforma, para poder participar. | Daniel Zuluaga | 3 |
| HU04 | Iniciar sesión | Como usuario, quiero iniciar sesión, para ver mi propia información. | Daniel Zuluaga | 3 |
| HU05 | Ver torneos y eventos | Como usuario, quiero ver los torneos y eventos disponibles, para decidir en cuál participar. | Karla Martín | 2 |
| HU06 | Hacer pronóstico | Como usuario, quiero hacer mi pronóstico antes de la hora de cierre, para participar en el evento. | Karla Martín | 5 |
| HU07 | Dar créditos iniciales | Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. | Karla Martín | 3 |
| HU08 | Ver saldo y movimientos | Como usuario, quiero ver mi saldo y mis movimientos, para saber cuántos créditos tengo. | Sebastián Barreto | 3 |
| HU09 | Ver mis pronósticos | Como usuario, quiero ver mis pronósticos y sus resultados, para saber si gané. | Sebastián Barreto | 3 |
| HU10 | Registrar resultado | Como administrador, quiero registrar el resultado oficial de un evento, para definir los ganadores. | Sebastián Barreto | 5 |
| HU11 | Repartir premios | Como administrador, quiero repartir los premios de un evento, para darle sus créditos a los ganadores. | Sebastián Barreto | 8 |
| HU12 | Cancelar evento | Como administrador, quiero cancelar un evento, para devolver los créditos a quienes participaron. | Dana Quevedo | 5 |
| HU13 | Corregir resultado | Como administrador, quiero corregir un resultado equivocado, para que los premios queden bien. | Dana Quevedo | 5 |
| HU14 | Corregir saldo | Como administrador, quiero corregir el saldo de un usuario indicando el motivo, para arreglar errores. | Dana Quevedo | 3 |
| HU15 | Revisar reportes | Como administrador, quiero ver reportes de torneos, participación y saldos, para detectar errores y atender reclamos. | Dana Quevedo | 5 |
| | | | **Total del sprint** | **63** |

## 4. Tablero del sprint backlog

_Estado final del Sprint 1: todas las historias terminadas._

| Por hacer | En progreso | En revisión | Hecho |
|---|---|---|---|
| | | | HU01 Crear torneo · 5 pts · Daniel<br>HU02 Programar evento · 5 pts · Daniel<br>HU03 Registrarme · 3 pts · Daniel<br>HU04 Iniciar sesión · 3 pts · Daniel<br>HU05 Ver torneos y eventos · 2 pts · Karla<br>HU06 Hacer pronóstico · 5 pts · Karla<br>HU07 Dar créditos iniciales · 3 pts · Karla<br>HU08 Ver saldo y movimientos · 3 pts · Sebastián<br>HU09 Ver mis pronósticos · 3 pts · Sebastián<br>HU10 Registrar resultado · 5 pts · Sebastián<br>HU11 Repartir premios · 8 pts · Sebastián<br>HU12 Cancelar evento · 5 pts · Dana<br>HU13 Corregir resultado · 5 pts · Dana<br>HU14 Corregir saldo · 3 pts · Dana<br>HU15 Revisar reportes · 5 pts · Dana |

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
| Mockups | ![Mockup HU01](Mockup-HU01.png) |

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
| Responsable | Daniel Zuluaga |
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
| Mockups | ![Mockup HU02](Mockup-HU02.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta indicar el formato de fecha y hora, y qué mensaje recibe el administrador cuando la hora de cierre no es anterior al inicio. | Karla Martín |
| Consistente | Es consistente con el backlog (cierre antes del inicio; tipos de pronóstico local/empate/visitante o ganador). El enunciado no aclara si el tipo de pronóstico se define por evento o por torneo; aquí se asumió por evento. | Karla Martín |
| Negociable | Es necesaria: los usuarios solo pueden pronosticar sobre eventos programados. | Karla Martín |
| Valiosa | Es valiosa porque define cómo y hasta cuándo se puede participar. | Karla Martín |
| Estimable | Se puede estimar con la descripción y los criterios (5 puntos). | Karla Martín |
| Pequeña | Tiene validaciones de fechas y dos tipos de pronóstico; es de tamaño medio y posiblemente tome más de 2 días. | Karla Martín |
| Comprobable | Es comprobable: basta crear eventos con cierre válido e inválido y revisar el tipo de pronóstico elegido. Faltaría definir qué ocurre si el cierre es exactamente igual al inicio. | Karla Martín |

### HU03 — Registrarme

| Identificador | HU03 |
|---|---|
| Nombre | Registrarme |
| Descripción | Como usuario, quiero registrarme en la plataforma, para poder participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Daniel Zuluaga |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario abre la opción Registrarme. |
| | 2. Diligencia sus datos y el identificador. |
| | 3. Oprime Registrarme. |
| | 4. El sistema verifica que el identificador no exista y crea la cuenta. |
| Criterios de aceptación | · No pueden existir dos usuarios con el mismo identificador. |
| | · Si el identificador ya existe, el sistema muestra un mensaje y no crea la cuenta. |
| | · Al registrarse con éxito, el usuario puede iniciar sesión. |
| Mockups | ![Mockup HU03](Mockup-HU03.png) |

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
| Responsable | Daniel Zuluaga |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario abre Iniciar sesión. |
| | 2. Escribe su identificador y contraseña. |
| | 3. Oprime Entrar. |
| | 4. El sistema valida las credenciales y le muestra únicamente su propia información. |
| Criterios de aceptación | · Cada usuario solo ve sus propios datos. |
| | · Con credenciales correctas, el usuario entra a la plataforma. |
| | · Con credenciales incorrectas, el sistema muestra un mensaje y no permite el acceso. |
| Mockups | ![Mockup HU04](Mockup-HU04.png) |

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
| Responsable | Karla Martín |
| Estimación | 2 puntos de historia |
| Paso a paso | 1. El usuario inicia sesión y abre Torneos y eventos. |
| | 2. El sistema lista los torneos con sus eventos. |
| | 3. El usuario revisa la hora de cierre y el estado (abierto o cerrado) para decidir en cuál participar. |
| Criterios de aceptación | · Se ve la hora de cierre y si el evento está abierto o cerrado. |
| | · Se listan los torneos con sus eventos disponibles. |
| | · Cada evento muestra su estado (abierto o cerrado) de forma visible. |
| Mockups | ![Mockup HU05](Mockup-HU05.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle y el mockup son completos. Hace falta especificar si se muestran los eventos ya cerrados y en qué orden se listan. | Dana Quevedo |
| Consistente | Es consistente: se ve la hora de cierre y el estado abierto o cerrado del evento. No es claro si un evento cerrado se puede seleccionar para ver su detalle. | Dana Quevedo |
| Negociable | Es necesaria: el usuario decide aquí en qué evento participar y es la entrada a HU06. | Dana Quevedo |
| Valiosa | Es valiosa porque le da al usuario la información para decidir. | Dana Quevedo |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (2 puntos). | Dana Quevedo |
| Pequeña | Es una HU de consulta, sencilla y con pocos criterios; se puede realizar en menos de 2 días. | Dana Quevedo |
| Comprobable | Es comprobable con pocos casos: un evento abierto, uno cerrado y la hora de cierre visible. | Dana Quevedo |

### HU06 — Hacer pronóstico

| Identificador | HU06 |
|---|---|
| Nombre | Hacer pronóstico |
| Descripción | Como usuario, quiero hacer mi pronóstico antes de la hora de cierre, para participar en el evento. La HU es de prioridad alta en el Product Backlog. |
| Responsable | Karla Martín |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El usuario inicia sesión y abre Torneos y eventos. |
| | 2. Elige un evento abierto y selecciona su pronóstico. |
| | 3. Oprime Confirmar pronóstico. |
| | 4. El sistema valida el cierre, el saldo y que no exista un pronóstico previo; descuenta el costo y lo registra en los movimientos. |
| Criterios de aceptación | · No se acepta el pronóstico después de la hora de cierre. |
| | · No se acepta si el usuario no tiene créditos suficientes. |
| | · Si el usuario da doble clic, el costo se cobra una sola vez. |
| | · Cada usuario hace un solo pronóstico por evento. |
| | · El cobro queda registrado en los movimientos del usuario. |

### HU07 — Dar créditos iniciales

| Identificador | HU07 |
|---|---|
| Nombre | Dar créditos iniciales |
| Descripción | Como administrador, quiero dar créditos iniciales a los usuarios, para que puedan participar. La HU hace parte de la primera entrega (prioridad alta). |
| Responsable | Karla Martín |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El administrador abre la lista de usuarios. |
| | 2. Selecciona un usuario y oprime Asignar. |
| | 3. Escribe la cantidad de créditos y confirma. |
| | 4. El sistema suma los créditos al saldo y registra el movimiento en el historial. |
| Criterios de aceptación | · Cada asignación de créditos queda registrada en el historial del usuario. |
| | · La asignación queda sumada al saldo del usuario. |
| | · El administrador confirma la operación antes de asignar los créditos. |
| Mockups | ![Mockup HU07](Mockup-HU07.png) |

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

Las demás historias del [Backlog](Backlog) (HU06, HU08 a HU15) se trabajan en el [Sprint 2 Backlog](Sprint-2-Backlog).

### HU08 — Ver saldo y movimientos

| Identificador | HU08 |
|---|---|
| Nombre | Ver saldo y movimientos |
| Descripción | Como usuario, quiero ver mi saldo y mis movimientos, para saber cuántos créditos tengo. La HU es de prioridad alta en el Product Backlog. |
| Responsable | Sebastián Barreto |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario inicia sesión y abre Mi saldo. |
| | 2. El sistema muestra el saldo actual. |
| | 3. El usuario revisa la lista de movimientos que explica su saldo. |
| Criterios de aceptación | · El saldo coincide con la suma de los movimientos. |
| | · Se muestra el saldo actual y la lista de movimientos del usuario. |
| | · El usuario solo ve su propio saldo y sus propios movimientos. |
| Mockups | ![Mockup HU08](Mockup-HU08.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | En general el detalle y el mockup son completos. Hace falta especificar si los movimientos se muestran paginados o en un orden definido. | Sebastián Barreto |
| Consistente | Es consistente: el saldo coincide con la suma de los movimientos. No es claro qué ve el usuario si no tiene movimientos. | Sebastián Barreto |
| Negociable | Es necesaria para la transparencia del libro mayor que plantea la visión del producto. | Sebastián Barreto |
| Valiosa | Es valiosa porque el usuario puede comprobar cuántos créditos tiene y por qué. | Sebastián Barreto |
| Estimable | Según la descripción y los criterios sí es posible estimar el tiempo (3 puntos). | Sebastián Barreto |
| Pequeña | Es una HU de consulta y se puede realizar en cerca de 2 días. | Sebastián Barreto |
| Comprobable | Es comprobable: se compara el saldo con la suma de los movimientos. Falta definir qué ocurre si no coinciden (se relaciona con HU15). | Sebastián Barreto |

### HU09 — Ver mis pronósticos

| Identificador | HU09 |
|---|---|
| Nombre | Ver mis pronósticos |
| Descripción | Como usuario, quiero ver mis pronósticos y sus resultados, para saber si gané. La HU es de prioridad alta en el Product Backlog. |
| Responsable | Sebastián Barreto |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El usuario inicia sesión y abre Mis pronósticos. |
| | 2. El sistema lista sus pronósticos con el evento y su estado. |
| | 3. El usuario revisa si cada pronóstico está pendiente, acertado o fallado. |
| Criterios de aceptación | · Cada pronóstico dice si está pendiente, acertado o fallado. |
| | · Se listan los pronósticos del usuario con el evento al que corresponden. |
| | · Cuando el administrador registra el resultado, el estado del pronóstico se actualiza. |
| Mockups | ![Mockup HU09](Mockup-HU09.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar qué datos del pronóstico se muestran además del estado (valor, evento, fecha). | Dana Quevedo |
| Consistente | Es consistente con el backlog: cada pronóstico es pendiente, acertado o fallado. Depende de que el pronóstico (HU06) y el resultado (HU10) existan. | Dana Quevedo |
| Negociable | Es necesaria para cerrar el ciclo de participación del usuario. | Dana Quevedo |
| Valiosa | Es valiosa porque responde a la pregunta del usuario: si ganó. | Dana Quevedo |
| Estimable | Se puede estimar con la descripción y los criterios (3 puntos). | Dana Quevedo |
| Pequeña | Es una HU de consulta sencilla y se puede realizar en menos de 2 días. | Dana Quevedo |
| Comprobable | Es comprobable con los tres estados. Falta saber qué estado se muestra si el evento se cancela (HU12). | Dana Quevedo |

### HU10 — Registrar resultado

| Identificador | HU10 |
|---|---|
| Nombre | Registrar resultado |
| Descripción | Como administrador, quiero registrar el resultado oficial de un evento, para definir los ganadores. La HU es de prioridad alta en el Product Backlog. |
| Responsable | Sebastián Barreto |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador abre un evento cerrado. |
| | 2. Selecciona el resultado oficial. |
| | 3. Oprime Registrar. |
| | 4. El sistema valida que el evento ya cerró y guarda el resultado. |
| Criterios de aceptación | · Solo se puede registrar el resultado cuando el evento ya cerró. |
| | · Si el evento no ha cerrado, el sistema no permite registrar el resultado y muestra un mensaje. |
| | · Solo el administrador puede registrar el resultado. |
| Mockups | ![Mockup HU10](Mockup-HU10.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar qué mensaje recibe el administrador si el evento aún no cerró. | Karla Martín |
| Consistente | Es consistente: solo se puede registrar cuando el evento ya cerró. No es claro si el resultado se puede registrar más de una vez (se relaciona con HU13). | Karla Martín |
| Negociable | Es necesaria: sin resultado oficial no hay ganadores ni premios. | Karla Martín |
| Valiosa | Es valiosa porque define los ganadores. | Karla Martín |
| Estimable | Se puede estimar con la descripción y los criterios (5 puntos). | Karla Martín |
| Pequeña | Debe actualizar los pronósticos de los usuarios; puede tomar más de 2 días. | Karla Martín |
| Comprobable | Es comprobable con un evento cerrado y uno abierto. Solo falta definir cómo se valida el resultado según el tipo de pronóstico. | Karla Martín |

### HU11 — Repartir premios

| Identificador | HU11 |
|---|---|
| Nombre | Repartir premios |
| Descripción | Como administrador, quiero repartir los premios de un evento, para darle sus créditos a los ganadores. La HU es de prioridad alta en el Product Backlog. |
| Responsable | Sebastián Barreto |
| Estimación | 8 puntos de historia |
| Paso a paso | 1. El administrador abre un evento con resultado registrado. |
| | 2. Revisa la lista de ganadores y sus premios. |
| | 3. Oprime Repartir premios y confirma. |
| | 4. El sistema acredita cada premio una sola vez y lo registra en el historial. |
| Criterios de aceptación | · Cada ganador recibe su premio una sola vez, aunque se repita el proceso. |
| | · El sistema suma el premio al saldo de cada ganador y lo registra en su historial. |
| | · Si el proceso se repite o se reintenta, no se vuelve a pagar a quien ya recibió su premio. |
| Mockups | ![Mockup HU11](Mockup-HU11.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar cómo se calcula el premio de cada ganador. | Daniel Zuluaga |
| Consistente | Es consistente con la visión del producto: evitar pagos duplicados ante reintentos. No es claro qué pasa si se reparten premios sin resultado registrado. | Daniel Zuluaga |
| Negociable | Es necesaria: es el cierre del flujo de créditos de un evento. | Daniel Zuluaga |
| Valiosa | Es valiosa porque entrega los créditos a los ganadores de forma verificable. | Daniel Zuluaga |
| Estimable | Se puede estimar, aunque tiene riesgo por la regla de no duplicar pagos (8 puntos). | Daniel Zuluaga |
| Pequeña | Es la HU más grande del sprint; por la idempotencia y el historial conviene dividirla (cálculo y reparto) si no cabe en el sprint. | Daniel Zuluaga |
| Comprobable | Es comprobable repitiendo el proceso y verificando un solo pago. Falta saber qué mensaje ve el administrador al repetir el proceso. | Daniel Zuluaga |

### HU12 — Cancelar evento

| Identificador | HU12 |
|---|---|
| Nombre | Cancelar evento |
| Descripción | Como administrador, quiero cancelar un evento, para devolver los créditos a quienes participaron. La HU es de prioridad media en el Product Backlog. |
| Responsable | Dana Quevedo |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador abre la lista de eventos. |
| | 2. Selecciona el evento y oprime Cancelar. |
| | 3. Confirma la cancelación en el cuadro de diálogo. |
| | 4. El sistema devuelve a cada usuario los créditos que usó y registra el movimiento. |
| Criterios de aceptación | · A cada usuario se le devuelven los créditos que usó. |
| | · El administrador confirma la cancelación antes de ejecutarla. |
| | · Las devoluciones quedan registradas en el historial de cada usuario. |
| Mockups | ![Mockup HU12](Mockup-HU12.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar si se puede cancelar un evento que ya tiene resultado. | Sebastián Barreto |
| Consistente | Es consistente con el backlog: se devuelven los créditos que cada usuario usó. No es claro qué estado final tienen los pronósticos del evento cancelado. | Sebastián Barreto |
| Negociable | Es una HU de prioridad media; puede entrar después de las historias esenciales. | Sebastián Barreto |
| Valiosa | Es valiosa porque protege a los usuarios ante eventos que no se juegan. | Sebastián Barreto |
| Estimable | Se puede estimar con la descripción y los criterios (5 puntos). | Sebastián Barreto |
| Pequeña | Debe devolver créditos a varios usuarios y registrar cada movimiento; puede tomar más de 2 días. | Sebastián Barreto |
| Comprobable | Es comprobable: se cancela con varios participantes y se revisan los saldos. Falta saber qué se espera si el evento ya se canceló. | Sebastián Barreto |

### HU13 — Corregir resultado

| Identificador | HU13 |
|---|---|
| Nombre | Corregir resultado |
| Descripción | Como administrador, quiero corregir un resultado equivocado, para que los premios queden bien. La HU es de prioridad media en el Product Backlog. |
| Responsable | Dana Quevedo |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador abre el evento con resultado equivocado. |
| | 2. Selecciona el resultado correcto y oprime Corregir. |
| | 3. El sistema guarda el resultado anterior. |
| | 4. El sistema corrige los premios según el nuevo resultado. |
| Criterios de aceptación | · Se guarda el resultado anterior y se corrigen los premios. |
| | · El resultado anterior queda guardado como historial. |
| | · Los premios se recalculan según el resultado corregido. |
| Mockups | ![Mockup HU13](Mockup-HU13.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar cómo se corrigen los premios ya entregados a usuarios equivocados. | Dana Quevedo |
| Consistente | Es consistente con el backlog: se guarda el resultado anterior y se corrigen los premios. Depende de HU10 y HU11. | Dana Quevedo |
| Negociable | Es una HU de prioridad media; puede entrar después de la entrega principal. | Dana Quevedo |
| Valiosa | Es valiosa porque evita que los errores humanos dejen premios mal entregados. | Dana Quevedo |
| Estimable | Se puede estimar, con incertidumbre por el recálculo de premios (5 puntos). | Dana Quevedo |
| Pequeña | Puede tomar más de 2 días por el recálculo de premios. | Dana Quevedo |
| Comprobable | Es comprobable con un resultado corregido y la revisión de saldos. Falta saber qué pasa si un usuario ya no tiene créditos para devolver. | Dana Quevedo |

### HU14 — Corregir saldo

| Identificador | HU14 |
|---|---|
| Nombre | Corregir saldo |
| Descripción | Como administrador, quiero corregir el saldo de un usuario indicando el motivo, para arreglar errores. La HU es de prioridad media en el Product Backlog. |
| Responsable | Dana Quevedo |
| Estimación | 3 puntos de historia |
| Paso a paso | 1. El administrador busca al usuario y abre Corregir saldo. |
| | 2. Indica el ajuste y escribe el motivo. |
| | 3. Oprime Corregir. |
| | 4. El sistema registra un nuevo movimiento sin borrar el original. |
| Criterios de aceptación | · El motivo es obligatorio y el movimiento original no se borra. |
| | · Si no se indica el motivo, el sistema no permite guardar la corrección. |
| | · La corrección se registra como un nuevo movimiento en el historial. |
| Mockups | ![Mockup HU14](Mockup-HU14.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar si la corrección puede ser positiva y negativa. | Karla Martín |
| Consistente | Es consistente: el motivo es obligatorio y el movimiento original no se borra, igual que la visión del producto. No es claro si hay un límite para el ajuste. | Karla Martín |
| Negociable | Es una HU de prioridad media; sirve de apoyo para errores. | Karla Martín |
| Valiosa | Es valiosa porque permite arreglar errores sin romper el historial. | Karla Martín |
| Estimable | Se puede estimar con la descripción y los criterios (3 puntos). | Karla Martín |
| Pequeña | Es una HU corta y se puede realizar en menos de 2 días. | Karla Martín |
| Comprobable | Es comprobable con y sin motivo y verificando que el movimiento original se conserva. | Karla Martín |

### HU15 — Revisar reportes

| Identificador | HU15 |
|---|---|
| Nombre | Revisar reportes |
| Descripción | Como administrador, quiero ver reportes de torneos, participación y saldos, para detectar errores y atender reclamos. La HU es de prioridad media en el Product Backlog. |
| Responsable | Dana Quevedo |
| Estimación | 5 puntos de historia |
| Paso a paso | 1. El administrador abre la opción Reportes. |
| | 2. Elige el reporte de torneos, participación o saldos. |
| | 3. El sistema muestra la información y destaca los usuarios cuyo saldo no cuadra con su historial. |
| Criterios de aceptación | · Muestra los usuarios cuyo saldo no cuadra con su historial. |
| | · Hay reportes de torneos, de participación y de saldos. |
| | · Se destacan los usuarios con diferencia entre saldo e historial. |
| Mockups | ![Mockup HU15](Mockup-HU15.png) |

**Revisión**

| Criterio | Comentario | Realizado por |
|---|---|---|
| Completo | El detalle y el mockup son completos. Hace falta especificar qué datos incluye cada reporte y si se pueden filtrar. | Daniel Zuluaga |
| Consistente | Es consistente con el backlog: muestra los usuarios cuyo saldo no cuadra. El enunciado no aclara si los reportes se pueden exportar. | Daniel Zuluaga |
| Negociable | Es una HU de prioridad media; puede entrar después de la entrega principal. | Daniel Zuluaga |
| Valiosa | Es valiosa porque permite detectar errores y atender reclamos. | Daniel Zuluaga |
| Estimable | Se puede estimar, aunque hay incertidumbre por el contenido de los reportes (5 puntos). | Daniel Zuluaga |
| Pequeña | Tiene tres reportes; puede tomar más de 2 días y podría dividirse por reporte. | Daniel Zuluaga |
| Comprobable | Es comprobable creando un saldo que no cuadra y verificando que aparece. | Daniel Zuluaga |

## 6. Entregables del Sprint 1

| Entregable | Estado |
|---|---|
| Retrospectiva Starfish con video de 2 min (ver [Retrospectiva Sprint 1](Retrospectiva-Sprint-1)) | Realizada: [Ver video](https://youtu.be/u1HXRlLExME) |
