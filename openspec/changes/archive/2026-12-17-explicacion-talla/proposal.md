# Proposal

## Why
El recomendador ya elige la talla, pero la respuesta solo incluye un texto libre (`detalle`) que explica la comparación: el usuario no puede distinguer de un vistazo qué zona de la prenda queda justa, bien u holgada, y la API no ofrece ese dato de forma estructurada para las tiendas que la integran.

## What Changes
- Calcular en `backend/app/recomendador.py`, para `pecho`, `cintura` y `cadera`, el estado de la prenda respecto al rango de la talla elegida: `justo` (medida por encima del rango), `bien` (dentro del rango) u `holgado` (medida por debajo del rango), usando la misma medida ajustada por `ajuste` que ya emplea el algoritmo.
- Incorporar el resultado en la respuesta de la API como un campo estructurado opcional `explicacion` en cada recomendación, con los tres ejes y sus valores comparisonables (`estado`, medida ajustada y rango), sin cambiar los campos existentes.
- Mostrar en la pestaña Recomendador, dentro de la `resultado-card` existente, una fila de indicadores por eje con color y texto visible (`Justa` / `Bien` / `Holgada`), usando variables de marca y `esc()` para cualquier texto.
- Alcance mínimo: la explicación se calcula y devuelve en `POST /api/usuarios/{usuario_id}/recomendaciones` (resultado fresco). En `GET .../recomendaciones` (historial) el campo queda ausente/`null` porque la explicación no se persiste; el historial y el CSV no cambian.

## Capabilities

### New Capabilities
- `explicacion-talla`: contrato de la explicación estructurada de la recomendación (cálculo, estados y campos de la respuesta API) y su presentación accesible en el Recomendador.

### Modified Capabilities
- Ninguna. La spec `historial` no cambia: no se modifica `GET .../recomendaciones` ni la exportación CSV.

## Impact
- Backend: `backend/app/recomendador.py` (nuevo cálculo estructurado), `backend/app/schemas.py` (modelos Pydantic nuevos y campo opcional en `RecomendacionOut`) y `backend/app/main.py` (propagar la explicación en `_salida_recomendacion` y en el flujo POST).
- Frontend: `frontend/app.js` (pintado de la explicación en `pintarResultados`) y `frontend/styles.css` (estilos de los indicadores de estado). `frontend/index.html` solo si hiciera falta un contenedor adicional; se prevé reutilizar `.resultado-card__medidas`.
- API: campo nuevo opcional `explicacion` en `RecomendacionOut`; Swagger/OpenAPI lo refleja. Sin nuevos endpoints.
- Base de datos: sin cambios. No se tocan `models.py`, `database/init.sql`, `seed.py` ni `.env`.
- Sin dependencias nuevas (Python o JS). Sin cambios en autenticación ni en `localStorage`.

## Fuera de alcance
- No persistir la explicación ni añadir columnas o migraciones; no modificar el esquema de la BD.
- No cambiar el algoritmo de elección de talla, los pesos, el desplazamiento por `ajuste` ni el `detalle` textual actual.
- No calcular ni mostrar la explicación en el historial ni en el CSV (spec `historial` intacta).
- No crear endpoints nuevos ni cambiar `POST /api/demo/tallaje` (mock).
- No añadir librerías, framework frontend, tests automatizados ni cambios de infraestructura Docker/Nginx.
