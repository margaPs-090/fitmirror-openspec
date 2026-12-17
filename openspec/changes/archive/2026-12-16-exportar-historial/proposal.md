# Proposal: exportar-historial

## Resumen
Agregar exportación del historial de recomendaciones a CSV desde la pestaña Historial, sin cambios de backend/esquema. Se genera en el frontend con datos ya disponibles, recargando con el límite máximo soportado por `GET /api/usuarios/{usuario_id}/recomendaciones?limite=200` antes de exportar para cubrir el historial dentro del tope demo.

## Problema / motivación
El usuario puede ver y borrar entradas del historial, pero no puede descargarlo para revisión externa (Excel/hoja de cálculo) ni compartir evidencia en demo. Se requiere un export simple y seguro, alineado con convención española y límites actuales del producto.

## Solución propuesta (A+)
- Botón **“Descargar CSV”** junto a “Actualizar” en la cabecera de Historial (`.cabecera-seccion`).
- Antes de exportar, se ejecuta una recarga del historial usando `GET /api/usuarios/{usuario_id}/recomendaciones?limite=200` (mismo origen que el listado actual).
- Generación CSV en el navegador (Blob + URL.createObjectURL + descarga). Sin dependencias nuevas.
- Columnas (10), orden fijo: `Fecha;Tienda;Sector;Talla;Ajuste;Altura (cm);Pecho (cm);Cintura (cm);Cadera (cm);Confianza (%)`.
- Formato: separador `;`, **BOM UTF-8** (`\ufeff`) al inicio, `text/csv;charset=utf-8`.
- Fecha/decimales: `creado_en` en formato ISO/legible tal como llega (sin reformateo adicional obligatorio salvo conservar el valor representable); decimales numéricos con **coma**. `confianza` como entero (%).
- Nombre de archivo: `fitmirror-historial-AAAA-MM-DD.csv` (fecha de descarga, sin acentos).
- No se incluyen campos `detalle` ni `id` ni datos sensibles adicionales (email/secreto).

## Seguridad y calidad del CSV
- **Anti-inyección de fórmulas**: si una celda de texto inicia con `=`, `+`, `-`, `@`, TAB o CR, anteponer `'` antes del valor escapado.
- **Escape CSV**: envolver en comillas dobles y duplicar `"` si el valor contiene `;`, `"`, salto de línea o coma.
- No se exporta `detalle` (llega vacío en GET) ni datos no presentes en `RecomendacionOut`.

## UX / accesibilidad (alineado con marca FitMirror)
- Botón `type="button"`, texto claro (“Descargar CSV”), clase `btn btn--secundario`, ubicación junto a “Actualizar” en contenedor `.acciones` para responsive.
- Estado: **deshabilitado** si no hay usuario (`fitmirror_usuario_id`) o si el historial está vacío; en ambos casos informar mediante `#mensaje-historial` (aria-live existente).
- Flujo: mientras se recarga para exportar, mostrar mensaje de estado (ej. “Preparando exportación…”) y deshabilitar botones relacionados para evitar doble envío; restaurar estado al finalizar/error.
- Confirmación/errores por `#mensaje-historial`; respetar `:focus-visible` y estilos de marca (morado/azul). Mantener español.

## Límites (fuera de alcance)
- No crear endpoint nuevo en backend.
- No modificar esquema/BD, ni `models.py`, ni `init.sql`, ni `seed.py`.
- No agregar filtros por tienda ni por rango de fechas en el export.
- No exportar `detalle` ni `id`.
- No cambios en autenticación (sigue usuario por `localStorage`).
- No nuevas dependencias JS/CSS.

## Impacto esperado
- Archivos frontend: `frontend/index.html`, `frontend/app.js`, `frontend/styles.css` (y `frontend/nginx.conf` solo si fuera estrictamente necesario; no se anticipa).
- Sin cambios en `backend/`.

## Riesgos y mitigaciones
- **Historial >200**: el API limita a 200; se documenta como tope demo (se exportan hasta 200 con recarga previa).
- **Caracteres especiales en tienda**: mitigados con escape CSV + prefijo anti-fórmula.
- **Pérdida de usuario en `localStorage`**: botón deshabilitado y mensaje guiado.