## 1. UI Historial (frontend)
- [x] [frontend] En `frontend/index.html` dentro de `#historial .cabecera-seccion`, envolver los controles en un contenedor `.acciones` (flex/wrap) que incluya `#btn-recargar-historial` y añadir botón `#btn-exportar-csv` (`type="button"`, clase `btn btn--secundario`, texto “Descargar CSV”) con `id` estable para `app.js`.
- [x] [frontend] En `frontend/styles.css`, verificado: no requirió cambios porque `.acciones` ya existía y cubría alineación, `gap`, `flex-wrap` y responsive.

## 2. Lógica de exportación (frontend)
- [x] [frontend] En `frontend/app.js`, añadir helpers: formateo de decimales con coma para medidas, serialización CSV con separador `;`, escape de comillas/saltos/coma y prefijo anti-fórmula (`= + - @`, TAB, CR) para celdas de texto.
- [x] [frontend] Implementar generación del CSV con BOM UTF-8, encabezado fijo: `Fecha;Tienda;Sector;Talla;Ajuste;Altura (cm);Pecho (cm);Cintura (cm);Cadera (cm);Confianza (%)`; filas mapeadas desde `RecomendacionOut` (`creado_en, tienda.nombre, tienda.sector, talla, ajuste, altura_cm, pecho_cm, cintura_cm, cadera_cm, confianza`). Excluir `detalle` e `id`.
- [x] [frontend] Implementar flujo de exportación: si no hay `estado.usuarioId`, deshabilitar botón y mostrar mensaje en `#mensaje-historial`. Antes de exportar, recargar historial con `GET /api/usuarios/{id}/recomendaciones?limite=200` (reutilizar `fetchJson`/flujo actual). Si tras carga no hay registros, deshabilitar exportación y mostrar mensaje informativo. Durante el proceso, deshabilitar botones de historial y mostrar estado (“Preparando exportación…”); al terminar descargar archivo `fitmirror-historial-AAAA-MM-DD.csv` y mostrar confirmación; en error mostrar mensaje de fallo.
- [x] [frontend] Conectar el botón `#btn-exportar-csv` al flujo anterior y asegurar que el estado habilitado/deshabilitado se sincronice con `cargarHistorial()`/pintado (incluyendo caso sin usuario).

## 3. Verificación manual [revisor]
- [ ] [revisor] Con usuario con historial: exportar CSV, abrir en Excel (es-ES) y verificar separador `;`, acentos/UTF-8, columnas y orden correctos, decimales con coma en medidas y `confianza` sin símbolo en celda.
- [ ] [revisor] Historial vacío o sin usuario: botón “Descargar CSV” deshabilitado y mensaje claro en `#mensaje-historial`.
- [ ] [revisor] Caso con valores que podrían iniciar con `=`, `+`, `-`, `@` o con `;`/comillas en nombre/sector de tienda: verificar que el CSV no se rompe y que la celda queda protegida (prefijo `'` cuando aplique) al abrir en hoja de cálculo.
- [ ] [revisor] Nombre de archivo `fitmirror-historial-AAAA-MM-DD.csv` correcto y descarga funcional en navegador usual.