# Sprint 2 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 3

| Enlace | URL |
|---|---|
| Código fuente | https://github.com/Danielzl12/matchpoint |
| Tablero de Trello (sprint y retrospectiva Starfish) | https://trello.com/b/LtNyZnp8/matchpoint |

En el Sprint 2 se desarrollan las 15 historias del [Backlog](Backlog), repartidas entre los cuatro integrantes. Cada persona trabaja en sus propios archivos para evitar conflictos al unir el código.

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
| HU01 | Crear torneo | Daniel Zuluaga | `app/torneos.py` | En revisión |
| HU02 | Programar evento | Daniel Zuluaga | `app/torneos.py` | En revisión |
| HU03 | Registrarme | Daniel Zuluaga | `app/auth.py` | En revisión |
| HU04 | Iniciar sesión | Daniel Zuluaga | `app/auth.py` | En revisión |
| HU05 | Ver torneos y eventos | Karla Martín | `app/participar.py` | En revisión |
| HU06 | Hacer pronóstico | Karla Martín | `app/participar.py` | En revisión |
| HU07 | Asignar créditos | Karla Martín | `app/creditos.py` | En revisión |
| HU08 | Ver saldo y movimientos | Sebastián Barreto | `app/consultas.py` | En revisión |
| HU09 | Ver mis pronósticos | Sebastián Barreto | `app/consultas.py` | En revisión |
| HU10 | Registrar resultado | Sebastián Barreto | `app/resultados.py` | En revisión |
| HU11 | Repartir premios | Sebastián Barreto | `app/resultados.py + ledger.py` | En revisión |
| HU12 | Cancelar evento | Dana Quevedo | `app/correcciones.py` | En revisión |
| HU13 | Corregir resultado | Dana Quevedo | `app/correcciones.py` | En revisión |
| HU14 | Corregir saldo | Dana Quevedo | `app/correcciones.py` | En revisión |
| HU15 | Reportes | Dana Quevedo | `app/reportes.py` | En revisión |

### Trabajo transversal

| Tarea | Responsable | Archivos | Estado |
|---|---|---|---|
| Rediseño de la interfaz (UI/UX): diseño simple en blanco y celeste, menú con enlace activo, tablas y formularios adaptados a celular | Sebastián Barreto | `app/static/style.css` y plantillas `app/templates/` | Entregado (PR #10) |
| Despliegue en Vercel con Supabase (Postgres) | Daniel Zuluaga | `api/index.py`, `vercel.json`, `app/db.py` | Entregado: https://matchpoint-red.vercel.app |

## 3. Entregables del Sprint 2

| Entregable | Estado |
|---|---|
| Código fuente en GitHub | Entregado: https://github.com/Danielzl12/matchpoint (15 HU unidas en main) |
| Review (video de máximo 8 min con todos los integrantes) | Pendiente |
| Retrospectiva Starfish (listas «Retro · …» del tablero de Trello; guion en `docs/RETROSPECTIVA.md` del repositorio) | Pendiente |

## 4. Tecnología

Python y Flask. SQLite en local y Postgres (Supabase) en producción, desplegado en Vercel (ver `docs/DESPLIEGUE.md`). Los créditos se registran en un libro de movimientos que no se puede editar ni borrar; las correcciones se hacen con movimientos nuevos.
