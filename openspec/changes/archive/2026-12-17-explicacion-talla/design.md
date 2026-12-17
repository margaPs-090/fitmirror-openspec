# Design

## Context

El motor `recomendar_talla()` ya calcula un diccionario `medidas` desplazado según `ajuste` (`ajustado` −4 cm, `regular` 0 cm, `holgado` +4 cm), puntúa cada fila de `tablas_tallas` y conserva la fila elegida (`elegida`). Hoy solo devuelve `ResultadoTallaje(tabla, confianza, detalle)` y `main.py` construye `RecomendacionOut` desde la fila persistida. El campo `detalle` contiene texto en español con la comparación, pero no es consumible por clientes. El historial (`GET`) devuelve directamente objetos ORM y el CSV se genera en el navegador; la spec `historial` no se toca. No hay migraciones: cualquier columna nueva obligaría a sincronizar `models.py` + `init.sql` y a reiniciar el volumen, lo que se descarta.

## Goals / Non-Goals

**Goals:**
- Exponer la comparación por eje como datos estructurados derivados de los mismos valores que ya usa el algoritmo, sin introducir estado persistido.
- Mantener la compatibilidad de `RecomendacionOut` y del historial para clientes existentes.
- Reutilizar la Tarjeta de resultado y el sistema de variables CSS de marca para una explicación legible, accesible y responsive.

**Non-Goals:**
- Cambiar la selección de talla, los pesos, el clamp de confianza ni el texto `detalle`.
- Persistir la explicación, recalcularla en el historial ni añadirla al CSV.
- Modificar `models.py`, `init.sql`, `seed.py`, Docker/Nginx ni `.env`.

## Decisions

### Contrato de la API afectado

Campo nuevo opcional en cada recomendación devuelta por `POST /api/usuarios/{usuario_id}/recomendaciones` (dentro de `RecomendacionesLoteOut.recomendaciones[]`):

```json
"explicacion": {
  "pecho":   { "estado": "justo",   "medida_cm": 101.0, "min_cm": 94.0, "max_cm": 100.0 },
  "cintura": { "estado": "bien",    "medida_cm": 82.0,  "min_cm": 78.0,  "max_cm": 86.0 },
  "cadera":  { "estado": "holgado", "medida_cm": 96.0,  "min_cm": 100.0, "max_cm": 108.0 }
}
```

- `estado`: `Literal["justo", "bien", "holgado"]`. Semántica respecto a la **medida ajustada** y al rango de la **fila elegida**:
  - `medida_cm > max_cm` → `justo` (la prenda queda ajustada en esa zona).
  - `min_cm <= medida_cm <= max_cm` → `bien`.
  - `medida_cm < min_cm` → `holgado`.
  - Los límites son inclusivos; no hay zona “ni justa ni holgada” dentro del rango.
- `medida_cm`: medida del usuario **después** de aplicar `DESPLAZAMIENTO_AJUSTE[ajuste]`; es el mismo número que se puntúa, no la medida cruda del perfil.
- `min_cm` / `max_cm`: límites correspondientes de `elegida` (`pecho_min/max`, `cintura_min/max`, `cadera_min/max`), convertidos a `float`.
- `RecomendacionOut.explicacion: Optional[ExplicacionTallaOut] = None`. Al ser opcional con valor por defecto, los clientes y el propio `GET` siguen funcionando sin el campo; Swagger muestra el nuevo esquema.
- Modelos Pydantic nuevos (en `schemas.py`, español): `EstadoPrenda`, `DimensionExplicacionOut`, `ExplicacionTallaOut`. No se altera `tabla_talla_id` ni ningún otro campo.
- Alcance: solo se calcula y se envía en el **POST fresco**. `GET .../recomendaciones` y el CSV siguen sin `explicacion` (campo `null`/ausente). Alternativa descartada: recalcular en `GET` porque exigiría recuperar la fila de talla por cada histórico, podría cambiar si la tabla se editara después y ampliaría la superficie sin que el usuario lo pida.

### 1) Cálculo en `recomendador.py`

- Extraer una función pequeña, pura y tipada, p. ej. `_explicar_dimension(nombre, valor, minimo, maximo) -> tuple[str, float, float, float]`, que devuelva `(estado, medida_cm, min_cm, max_cm)` con la regla anterior. Reutilizar el mismo `_texto_dimension` para `detalle` o mantenerlo intacto: la inclusión de los límites debe coincidir con `_puntuar_dimension` (fuera de rango ⇒ exceso > 0).
- Tras elegir `elegida`, construir un `ExplicacionTallaOut` (o un dataclass interno de `recomendador.py` que `main.py` convierta) con las tres dimensiones en el orden `pecho`, `cintura`, `cadera`. Añadir `explicacion` a `ResultadoTallaje` sin quitar `detalle`.
- No se tocan `PESOS`, `DESPLAZAMIENTO_AJUSTE`, `PENALIZACION_CENTRO`, el clamp `0.55–0.98` ni la lógica de empate.

### 2) Propagación en `main.py`

- Ampliar `_salida_recomendacion(rec, detalle="", explicacion=None)` para asignar el campo al construir `RecomendacionOut`.
- En `crear_recomendaciones`, guardar temporalmente `resultado.explicacion` junto a `(recomendacion, detalle)` y pasarlo al construir la salida tras `db.commit()`/`db.refresh()`.
- No modificar `listar_recomendaciones` ni las rutas de tiendas/usuarios. `detalle` sigue siendo el texto mostrado en el historial y en la tarjeta.

### 3) UI en el Recomendador

- En `pintarResultados`, por cada recomendación con `explicacion`, generar tres chips adicionales dentro de `.resultado-card__medidas` (sin cambiar `index.html`). Cada chip lleva el nombre del eje, el texto visible `Justa` / `Bien` / `Holgada` y, entre paréntesis, la medida ajustada y el rango; p. ej. `Pecho · Justa (101 cm; 94–100 cm)`.
- Mapa de presentación: `justo → "Justa"`, `bien → "Bien"`, `holgado → "Holgada"` (femenino por referirse a “la prenda”). El texto acompaña siempre al color; el color nunca es el único indicador.
- Clases nuevas `indicador-ajuste` e `indicador-ajuste--justo|--bien|--holgado`, con variables CSS nuevas `--ajuste-justo`, `--ajuste-bien`, `--ajuste-holgado` en `:root`. Tonos claros legibles sobre el fondo azul noche de `.resultado-card` (rosa suave, verde menta y azul claro) con contraste AA; se conservan `--morado`, `--lavanda`, `.btn`, `:focus-visible` y `prefers-reduced-motion`.
- Si `explicacion` falta o un eje no trae datos, no se pintan chips de ese eje y la tarjeta sigue mostrando medidas, detalle y fecha. Todo valor dinámico pasa por `esc()` antes de `innerHTML`. Sin dependencias JS ni cambios en `nginx.conf`.

## Risks / Trade-offs

- [La medida ajustada puede diferir de la medida del perfil que ve el usuario] → El chip indica explícitamente “ajuste aplicado” y muestra la medida y el rango usados; `detalle` sigue disponible como contexto.
- [Cambiar el tipo de `creadas` en `main.py` podría filtrar tuplas incorrectas] → Se actualiza el tipado y el desempaquetado en el mismo bloque; la verificación manual en Swagger cubre el POST con una y con varias tiendas.
- [Pydantic podría rechazar un valor inesperado de `estado`] → El generador usa solo las tres constantes definidas; los clientes antiguos reciben un campo adicional que pueden ignorar.
- [Contraste de los tonos sobre la tarjeta oscura] → Se eligen tonos claros y se revisa visualmente en pantalla y con `prefers-color-scheme`/zoom; el texto visible evita depender solo del color.
- [Sin tests automatizados] → Verificación manual con Swagger y UI, incluyendo los tres estados y el caso sin `explicacion`; no se inventan pruebas.

## Migration Plan

Sin migración de datos: el campo es derivado y opcional. Despliegue habitual con `docker compose up --build` (no basta con reiniciar: las imágenes copian el código). Para probar desde cero, `docker compose down -v` + `up --build` reinicia `init.sql`, aunque este cambio no altera el esquema. Rollback: retirar el campo de los esquemas y del pintado; los registros ya guardados en el historial no se ven afectados.

## Open Questions

Ninguna que afecte al alcance, el contrato o las tareas. Se asume que el estado se refiere a **cómo queda la prenda** (justa / bien / holgada) y no a la preferencia de ajuste elegida por el usuario, coherente con `medida_cm > max_cm ⇒ justo`.
