# Tasks

## 1. Contrato Pydantic (backend)

- [x] 1.1 [backend] En `backend/app/schemas.py`, añadir los modelos `EstadoPrenda` (`Literal["justo", "bien", "holgado"]`), `DimensionExplicacionOut` (`estado`, `medida_cm`, `min_cm`, `max_cm` como `float`) y `ExplicacionTallaOut` (`pecho`, `cintura`, `cadera`) en español, y verificar que el archivo sigue importándose sin errores (`python -c "from app import schemas"` desde `backend/` o comprobación equivalente al reconstruir la imagen).
- [x] 1.2 [backend] Añadir `explicacion: Optional[ExplicacionTallaOut] = None` a `RecomendacionOut` sin tocar sus campos actuales, y verificar en `/api/docs` que el esquema de `RecomendacionOut` incluye el campo opcional y que `GET /api/usuarios/{id}/recomendaciones` sigue devolviendo la forma previa.

## 2. Cálculo de la explicación (backend)

- [x] 2.1 [backend] En `backend/app/recomendador.py`, implementar el helper tipado que clasifica cada eje con la regla `medida_cm > max_cm -> justo`, `min_cm <= medida_cm <= max_cm -> bien`, `medida_cm < min_cm -> holgado`, usando la medida ya desplazada por `ajuste` y los límites de la fila elegida; verificar con un ejemplo manual de los tres casos que la clasificación coincide con el signo del exceso de `_puntuar_dimension`.
- [x] 2.2 [backend] Ampliar `ResultadoTallaje` con `explicacion` y construirla en `recomendar_talla()` para `pecho`, `cintura` y `cadera` en ese orden, dejando `detalle`, pesos, desplazamiento y confianza intactos; verificar que el valor de `medida_cm` es el mismo que se puntúa (p. ej. con `ajuste=holgado`, medida del perfil + 4 cm).

## 3. Propagación en la API (backend)

- [x] 3.1 [backend] Ampliar `_salida_recomendacion` en `backend/app/main.py` para aceptar y asignar `explicacion`, y ajustar `crear_recomendaciones` para guardar `resultado.explicacion` junto a cada recomendación y pasársela al construir la salida del POST; verificar que no se modifica `listar_recomendaciones`.
- [x] 3.2 [backend] Reconstruir con `docker compose up --build` y verificar en Swagger (`POST /api/usuarios/{id}/recomendaciones`) que cada recomendación incluye `explicacion` con los tres ejes y que el estado es coherente con `ajuste`, la medida y el rango devueltos; verificar además una petición a todas las tiendas activas (sin `tienda_id`).

## 4. Pintado en el Recomendador (frontend)

- [x] 4.1 [frontend] En `frontend/app.js`, dentro de `pintarResultados`, renderizar los chips de explicación de cada eje sobre `.resultado-card__medidas` con texto visible `Justa`/`Bien`/`Holgada`, medida ajustada y rango, aplicando `esc()` a todo valor dinámico y omitiendo los ejes sin datos; verificar que una respuesta sin `explicacion` sigue pintando la tarjeta igual que antes.
- [x] 4.2 [frontend] En `frontend/styles.css`, añadir `--ajuste-justo`, `--ajuste-bien` y `--ajuste-holgado` en `:root` y las clases `.indicador-ajuste` con variantes por estado (tonos claros contrastables sobre `.resultado-card`, borde o peso adicional), sin tocar `.btn`, `:focus-visible` ni `prefers-reduced-motion`; verificar que `index.html` no necesita cambios y que no se añaden dependencias.

## 5. Verificación manual integral [revisor]

- [ ] 5.1 [revisor] Con el perfil de demo, pedir una recomendación con `ajustado`, `regular` y `holgado` y comprobar en la UI que los tres estados posibles aparecen con color y texto, que la medida mostrada corresponde a la ajustada y que el rango es el de la talla recomendada.
- [ ] 5.2 [revisor] Comprobar en Swagger la respuesta del POST (una tienda y "todas") y en `GET /api/usuarios/{id}/recomendaciones?limite=50` que el historial sigue sin `explicacion` y que el CSV exportado mantiene sus 10 columnas originales.
- [ ] 5.3 [revisor] Revisar la pestaña Recomendador a anchos de escritorio y móvil: chips legibles, contraste suficiente, foco visible y sin desbordes; confirmar que no aparecen errores en la consola del navegador.

> Nota de archivo (2026-12-17): verificación estática PASS (sin fallos de código reportados por el revisor). Las pruebas manuales 5.1–5.3 quedaron pendientes/no ejecutadas en este entorno; no se marcan como ejecutadas.
