# Sprint 2 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 3

| Enlace | URL |
|---|---|
| Código fuente | https://github.com/Danielzl12/matchpoint |
| Tablero de Trello (sprint y retrospectiva Starfish) | https://trello.com/b/LtNyZnp8/matchpoint |

En el Sprint 2 se desarrollan las 15 historias del [Backlog](Backlog), repartidas entre los cuatro integrantes. Cada persona trabaja en sus propios archivos para evitar conflictos al unir el código.

## Resumen del sprint

| Meta | Resultado |
|---|---|
| Historias terminadas | 15 de 15 (HU01 a HU15) |
| Aplicación desplegada | Sí: Vercel con base de datos en Supabase (Postgres) |
| Pruebas | 35 pruebas automáticas y verificación de las 15 historias en la aplicación desplegada |
| Retrospectiva | Realizada con Starfish (ver [Retrospectiva Sprint 2](Retrospectiva-Sprint-2)) |

## 1. Reparto de historias

| Integrante | Historias |
|---|---|
| Daniel Zuluaga | HU01, HU02, HU03, HU04 |
| Karla Martín | HU05, HU06, HU07 |
| Sebastián Barreto | HU08, HU09, HU10, HU11 y rediseño de la interfaz (UI/UX) |
| Dana Quevedo | HU12, HU13, HU14, HU15 |

## 2. Detalle

| ID | Nombre | Responsable | Archivo | Estado |
|---|---|---|---|---|
| HU01 | Crear torneo | Daniel Zuluaga | `app/torneos.py` | Hecho |
| HU02 | Programar evento | Daniel Zuluaga | `app/torneos.py` | Hecho |
| HU03 | Registrarme | Daniel Zuluaga | `app/auth.py` | Hecho |
| HU04 | Iniciar sesión | Daniel Zuluaga | `app/auth.py` | Hecho |
| HU05 | Ver torneos y eventos | Karla Martín | `app/participar.py` | Hecho |
| HU06 | Hacer pronóstico | Karla Martín | `app/participar.py` | Hecho |
| HU07 | Asignar créditos | Karla Martín | `app/creditos.py` | Hecho |
| HU08 | Ver saldo y movimientos | Sebastián Barreto | `app/consultas.py` | Hecho |
| HU09 | Ver mis pronósticos | Sebastián Barreto | `app/consultas.py` | Hecho |
| HU10 | Registrar resultado | Sebastián Barreto | `app/resultados.py` | Hecho |
| HU11 | Repartir premios | Sebastián Barreto | `app/resultados.py + ledger.py` | Hecho |
| HU12 | Cancelar evento | Dana Quevedo | `app/correcciones.py` | Hecho |
| HU13 | Corregir resultado | Dana Quevedo | `app/correcciones.py` | Hecho |
| HU14 | Corregir saldo | Dana Quevedo | `app/correcciones.py` | Hecho |
| HU15 | Reportes | Dana Quevedo | `app/reportes.py` | Hecho |

### Trabajo transversal

| Tarea | Responsable | Archivos | Estado |
|---|---|---|---|
| Rediseño de la interfaz (UI/UX): diseño simple en blanco y celeste, menú con enlace activo, tablas y formularios adaptados a celular | Sebastián Barreto | `app/static/style.css` y plantillas `app/templates/` | Entregado (PR #10) |
| Despliegue en Vercel con Supabase (Postgres) | Daniel Zuluaga | `api/index.py`, `vercel.json`, `app/db.py` | Entregado: https://matchpoint-red.vercel.app |
| Pruebas de funcionamiento: pruebas automáticas y verificación de las 15 historias en la aplicación desplegada (registro, pronósticos, resultados, cancelaciones, correcciones y reportes) | Equipo | `tests/` | Realizado |
| Documentación para la evaluación: README con enlaces, equipo, historias y reglas supuestas | Daniel Zuluaga | `README.md` | Entregado |

## 3. Entregables del Sprint 2

| Entregable | Estado |
|---|---|
| Código fuente en GitHub | Entregado: https://github.com/Danielzl12/matchpoint (15 HU unidas en main) |
| Aplicación desplegada | Entregado: https://matchpoint-red.vercel.app |
| Review (video de máximo 8 min con todos los integrantes) | Realizado |
| Retrospectiva Starfish (ver [Retrospectiva Sprint 2](Retrospectiva-Sprint-2) y el tablero de Trello) | Realizada |

## 4. Tecnología

Python y Flask. SQLite en local y Postgres (Supabase) en producción, desplegado en Vercel (ver `docs/DESPLIEGUE.md`). Los créditos se registran en un libro de movimientos que no se puede editar ni borrar; las correcciones se hacen con movimientos nuevos.
