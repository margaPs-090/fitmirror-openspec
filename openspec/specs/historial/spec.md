# Historial Specification

## Purpose
TBD.

## Requirements

### Requirement: Exportación CSV del historial desde la interfaz
El sistema SHALL permitir descargar el historial de recomendaciones del usuario autenticado en la pestaña Historial como un archivo CSV generado en el cliente, usando los datos obtenidos desde `GET /api/usuarios/{usuario_id}/recomendaciones?limite=200`.

#### Scenario: Usuario con historial exporta CSV
- **WHEN** el usuario tiene un `usuario_id` válido en `localStorage`, hay al menos una recomendación cargada o disponible tras recargar, y activa "Descargar CSV"
- **THEN** el sistema recarga el historial con límite 200, genera un CSV con encabezado `Fecha;Tienda;Sector;Talla;Ajuste;Altura (cm);Pecho (cm);Cintura (cm);Cadera (cm);Confianza (%)`, usa separador `;`, incluye BOM UTF-8 y descarga `fitmirror-historial-AAAA-MM-DD.csv`

#### Scenario: Usuario sin historial o sin sesión
- **WHEN** no existe `usuario_id` en `localStorage` o el historial no contiene recomendaciones
- **THEN** el botón "Descargar CSV" está deshabilitado y se muestra un mensaje informativo en `#mensaje-historial`

#### Scenario: Sanitización anti-inyección y escape
- **WHEN** el CSV incluye campos de texto (por ejemplo `tienda.nombre` o `tienda.sector`) que inician con `=`, `+`, `-`, `@`, TAB o CR, o que contienen `;`, `"`, comas o saltos de línea
- **THEN** el sistema aplica prefijo `'` cuando corresponde y/o envuelve en comillas con duplicado de `"` según reglas CSV para evitar rotura e inyección de fórmulas en hojas de cálculo

#### Scenario: Exclusión de campos sensibles/no requeridos
- **WHEN** se genera el CSV
- **THEN** no se incluyen `detalle`, `id` ni datos de secretos; solo las columnas definidas en el mapeo del cambio
