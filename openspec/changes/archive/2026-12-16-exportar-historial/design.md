# Design: exportar-historial

## Contexto
- Frontend estático (sin bundler). Lógica en `frontend/app.js`, vista Historial en `frontend/index.html`, estilos en `frontend/styles.css`.
- API existente: `GET /api/usuarios/{usuario_id}/recomendaciones?limite=50` (máx 200). Devuelve `RecomendacionOut[]` con campos: `id, tabla_talla_id, talla, ajuste, altura_cm, pecho_cm, cintura_cm, cadera_cm, confianza, creado_en, tienda:{id,nombre,sector}, detalle`.
- El historial se renderiza en tabla (#tabla-historial) y se guarda en `estado.recomendaciones`.

## Decisiones

### 1) Enfoque de exportación (A+)
- **Generar CSV en el frontend**. No se agrega endpoint backend.
- Antes de exportar: invocar `cargarHistorial()`/flujo equivalente usando `limite=200` (mismo helper `fetchJson` a `/api/usuarios/{id}/recomendaciones?limite=200`) para tener la vista actualizada dentro del tope soportado.
- Construcción en memoria: array de filas → serialización CSV → `Blob(['\ufeff' + contenido], { type: 'text/csv;charset=utf-8' })` → enlace temporal `a[download]` + `click()` + revocación.

### 2) Contrato de datos (mapeo)
Fuente: `RecomendacionOut` (sin `usuario_id`, sin `tienda_nombre` plano, sin `talla_recomendada`). Mapeo a columnas:
| CSV | Origen |
|-----|--------|
| Fecha | `creado_en` (ISO/string recibido; no convertir zona salvo que ya venga formateado; mantener representación estable) |
| Tienda | `tienda.nombre` |
| Sector | `tienda.sector` |
| Talla | `talla` |
| Ajuste | `ajuste` |
| Altura (cm) | `altura_cm` |
| Pecho (cm) | `pecho_cm` |
| Cintura (cm) | `cintura_cm` |
| Cadera (cm) | `cadera_cm` |
| Confianza (%) | `confianza` (entero) |

Excluir: `detalle`, `id`, `tabla_talla_id`, `tienda.id`. No se exportan secretos ni email.

### 3) Formato CSV
- Separador: `;`
- Encabezado en primera fila con los nombres exactos indicados.
- BOM UTF-8 al inicio del archivo.
- Decimales numéricos con coma (ej. `171,5`) para coherencia es-ES en campos de medidas.
- `confianza`: número entero seguido implícito de `%` en el encabezado (valor numérico sin símbolo en la celda, ej. `87`).
- Fin de línea: `\n`.

### 4) Sanitización y escape
- Función `csvEscape(valor)`:
  - Convertir a string; `null/undefined` → cadena vacía.
  - Detectar si debe forzarse prefijo anti-fórmula: si el texto resultante (antes de comillas externas finales de wrapping, sobre la cadena base) inicia con `=`, `+`, `-`, `@`, `\t` o `\r`, anteponer `'`.
  - Si contiene `;`, `"`, `\n`, `\r` o `,`, envolver en comillas dobles y duplicar cada `"` interno.
- Aplicar a todos los campos exportados (incluyendo números formateados como string).

### 5) UI / flujo
- En `#historial .cabecera-seccion`: agregar contenedor `.acciones` (flex, wrap) que agrupe `#btn-recargar-historial` y nuevo botón `#btn-exportar-csv` (`type="button"`, clase `btn btn--secundario`).
- Reglas de habilitación:
  - Deshabilitado si `!estado.usuarioId`.
  - Deshabilitado si `estado.recomendaciones.length === 0` (tras última carga conocida) o si no hay usuario.
  - Durante exportación (recarga + generación), deshabilitar ambos botones y mostrar mensaje en `#mensaje-historial`.
- Mensajes (ejemplos): “Inicia sesión para exportar tu historial.”; “No hay recomendaciones para exportar.”; “Preparando exportación…”; “CSV descargado.”; error de red → mensaje existente de historial o “No se pudo preparar la exportación.”.

### 6) Accesibilidad
- Botón con texto visible “Descargar CSV”.
- `#mensaje-historial` mantiene `aria-live="polite"` (ya existente). No introducir cambios que rompan foco; `:focus-visible` cubierto por estilos globales.
- Orden de tabulación lógico dentro de `.acciones`.

### 7) Compatibilidad y límites
- Sin dependencias externas. API máx 200: se comunica implícitamente por comportamiento (exporta lo que retorna la recarga con límite 200). No se implementa paginación automática adicional.
- No se modifica `nginx.conf` salvo necesidad no prevista (descarga es client-side).

## Alternativas consideradas
- Endpoint backend `GET .../recomendaciones/export.csv`: descartado por decisión del usuario (A+), evita ampliar superficie API y mantiene cambio acotado a frontend.
- Exportar incluyendo `detalle`: descartado (no persistido en GET, ruido).
