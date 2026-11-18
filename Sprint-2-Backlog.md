# Sprint 2 Backlog — MatchPoint

**Cliente:** Nexo Digital Labs **Equipo:** Equipo 3

| Enlace | URL |
|---|---|
| Código fuente | https://github.com/Danielzl12/matchpoint |
| Tablero de Trello | https://trello.com/b/LtNyZnp8/matchpoint |
| Aplicación desplegada | https://matchpoint-red.vercel.app |

En el [Sprint 1](Sprint-1-Backlog) se construyeron las 15 historias del [Backlog](Backlog). El Sprint 2 lleva MatchPoint a producción y mejora su interfaz: despliegue en Vercel, base de datos en Supabase y rediseño de la experiencia de usuario (UI/UX).

## 1. Resumen del sprint

| Meta | Resultado |
|---|---|
| Interfaz rediseñada (UI/UX) | Diseño simple en blanco y celeste, adaptado a celular |
| Aplicación desplegada | Sí: https://matchpoint-red.vercel.app |
| Base de datos en la nube | Sí: Postgres en Supabase |
| Pruebas | 35 pruebas automáticas y verificación de las 15 historias en la aplicación desplegada |
| Retrospectiva | Realizada con Starfish (ver [Retrospectiva Sprint 2](Retrospectiva-Sprint-2)) |

## 2. Reparto y estado

| Tarea | Responsable | Archivos | Estado |
|---|---|---|---|
| Rediseño de la interfaz (UI/UX): encabezado celeste, menú con enlace activo, formularios, tablas y botones adaptados a celular | Sebastián Barreto | `app/static/style.css` y plantillas `app/templates/` | Hecho |
| Base de datos en Supabase (Postgres): esquema, rol de la aplicación y seguridad por tabla | Daniel Zuluaga | `app/esquema_postgres.sql` | Hecho |
| Compatibilidad SQLite (local) y Postgres (producción) | Daniel Zuluaga | `app/db.py` | Hecho |
| Despliegue en Vercel | Daniel Zuluaga | `api/index.py`, `vercel.json` | Hecho |
| Pruebas en la aplicación desplegada: registro, pronósticos, resultados, cancelaciones, correcciones y reportes | Equipo | `tests/` | Hecho |
| Documentación para la evaluación: README y guía de despliegue | Daniel Zuluaga | `README.md`, `docs/DESPLIEGUE.md` | Hecho |

## 3. Entregables del Sprint 2

| Entregable | Estado |
|---|---|
| Código fuente en GitHub | Entregado: https://github.com/Danielzl12/matchpoint |
| Aplicación desplegada | Entregado: https://matchpoint-red.vercel.app |
| Review (video de máximo 8 min con todos los integrantes) | Realizado |
| Retrospectiva Starfish (ver [Retrospectiva Sprint 2](Retrospectiva-Sprint-2) y el tablero de Trello) | Realizada |

## 4. Tecnología

Python y Flask. SQLite en local y Postgres (Supabase) en producción, desplegado en Vercel (ver `docs/DESPLIEGUE.md`). Los créditos se registran en un libro de movimientos que no se puede editar ni borrar; las correcciones se hacen con movimientos nuevos.
