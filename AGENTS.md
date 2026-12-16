# AGENTS.md

FitMirror AI — demo app for a fictional class client: FastAPI + PostgreSQL + static HTML/CSS/JS behind Nginx, run entirely with Docker Compose. There is no frontend build step or package manager, and no automated tests, lint, or typecheck.

## Objetivos
- Recomendar la talla que mejor queda en cada tienda según las medidas del usuario.
- Reducir devoluciones y ofrecer una API que las tiendas puedan integrar.

## Estructura de directorios
- `backend/app/` API y lógica; `frontend/` interfaz; `database/` esquema.
- `openspec/` specs y cambios; `.opencode/` agentes, skills y plugins; `capturas/` evidencias.

## Convenciones
- Python: PEP 8, snake_case, tipos en las funciones. JavaScript: camelCase, sin dependencias.
- Commits breves en español. Una rama `feature/<nombre>` por funcionalidad.

## Diseño y seguridad
- Marca morado y azul oscuro, responsive y accesible (skills `fitmirror-marca` y `web-designer`).
- Validar entradas con Pydantic, escapar texto en el navegador y no subir secretos.

## Instrucciones para los agentes
- Todo cambio sigue OpenSpec: explorar, proponer, implementar, verificar y archivar.
- El orquestador delega; cada agente carga sus skills e informa de cuáles ha usado.
- Actualizar README.md y este archivo al archivar un cambio.

## Run & verify

- `docker compose up --build` — start everything.
  - UI: <http://localhost:8080>
  - Swagger: <http://localhost:8080/api/docs>
  - Health: <http://localhost:8000/api/salud>
- Backend and frontend files are `COPY`'d into their images (no bind mounts, no `--reload`). After editing `backend/`, `frontend/*.html|css|js`, or Dockerfiles, rerun `docker compose up --build`; a plain restart serves stale code.
- Verification is manual (Swagger or `curl http://localhost:8080/api/...`). No test suite exists.
- `docker compose down -v` wipes the Postgres volume. This is required to re-run `database/init.sql` after schema changes.

## Architecture

- `frontend/`: no framework. `index.html` + one `app.js` + `styles.css`; `nginx.conf` serves static files and proxies `/api/` to `backend:8000`.
- `backend/app/main.py`: all routes. `recomendador.py`: talla algorithm (ajuste shifts measures ±4 cm; weights pecho 0.5 / cintura 0.25 / cadera 0.25; confidence clamp). `models.py` SQLAlchemy, `schemas.py` Pydantic, `seed.py` idempotent tallas seed, `database.py` engine/session.
- `database/init.sql`: full schema, demo stores, and tallas. Only executed when Postgres initializes an empty volume.
- Compose services: `db` (postgres:16), `backend` (uvicorn :8000), `frontend` (nginx :80 → host 8080). Defaults work without `.env`; copy `.env.example` to `.env` only to change ports/credentials.

## Gotchas

- **Schema is defined twice**: `database/init.sql` and `backend/app/models.py`. Keep both in sync. On startup the backend runs `Base.metadata.create_all()` + `sembrar_tablas_tallas()`, which creates missing tables/rows only — it will not alter existing columns. For changes to existing tables, edit `init.sql` **and** reset the volume (or migrate manually).
- **Seed data is duplicated**: stores/tallas in `init.sql`, tallas in `seed.py` (`TABLAS_POR_TIENDA`). Update both, or a fresh volume and an existing one will diverge.
- **Spanish everywhere**: user-facing text, API fields, DB columns, docs, and code comments are Spanish. Preserve this convention in new code.
- **No auth**: users are identified by email; the frontend stores the user id in `localStorage` under `fitmirror_usuario_id`.
- `POST /api/demo/tallaje` is a fixed-formula mock (height/weight → measurements), not real AI or image processing. The real recommender compares profile measures against each store's `tablas_tallas`.
- Do not modify or display `.env` (gitignored); `.env.example` is the committed template.
