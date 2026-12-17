# explicacion-talla Specification

## Purpose
Expone de forma estructurada y accesible cómo queda cada zona de la prenda (pecho, cintura y cadera) para una talla recomendada, con estados justo/bien/holgado, para orientar al usuario en el Recomendador y a las tiendas que integran la API sin persistir datos nuevos.

## Requirements

### Requirement: Explicación estructurada por medida en la respuesta de recomendación
El sistema SHALL devolver, en cada recomendación de `POST /api/usuarios/{usuario_id}/recomendaciones`, un campo `explicacion` con un objeto para cada una de las claves `pecho`, `cintura` y `cadera`. Cada objeto SHALL contener `estado` (`justo`, `bien` u `holgado`), `medida_cm`, `min_cm` y `max_cm`, y la respuesta SHALL mantener todos los campos existentes de la recomendación.

#### Scenario: Recomendación con explicación completa
- **WHEN** se crea una recomendación con una tabla de tallas disponible
- **THEN** la respuesta incluye `explicacion.pecho`, `explicacion.cintura` y `explicacion.cadera`, cada uno con `estado`, `medida_cm`, `min_cm` y `max_cm`, además de los campos previos `talla`, `ajuste`, `confianza`, `detalle` y `tienda`.

#### Scenario: Clasificación por posición respecto al rango
- **WHEN** la medida ajustada de un eje es mayor que `max_cm`, está entre `min_cm` y `max_cm` (inclusive), o es menor que `min_cm`
- **THEN** el `estado` de ese eje es respectivamente `justo`, `bien` u `holgado`, aplicando el mismo desplazamiento por `ajuste` (±4 cm) que usa el cálculo de la talla.

#### Scenario: Compatibilidad del historial y del contrato previo
- **WHEN** se consulta `GET /api/usuarios/{usuario_id}/recomendaciones` o un cliente interpreta una respuesta sin `explicacion`
- **THEN** la respuesta mantiene su forma anterior y `explicacion` está ausente o es `null`; no se persiste ni se calcula la explicación en el historial.

### Requirement: Presentación accesible de la explicación en el Recomendador
El sistema SHALL mostrar en cada tarjeta de resultado del Recomendador los tres estados de `explicacion` con texto visible y color, sin depender solo del color, reutilizando la tarjeta de resultado existente y las variables de marca FitMirror.

#### Scenario: Usuario ve la explicación tras recomendar
- **WHEN** `pintarResultados` recibe una recomendación con `explicacion` y el usuario está en la pestaña Recomendador
- **THEN** la tarjeta muestra un indicador por eje con el nombre del eje, el texto visible `Justa`, `Bien` u `Holgada` según el `estado`, un color coherente por estado y la medida/rango mostrados con el mismo formato que las medidas actuales.

#### Scenario: Ausencia de explicación en respuestas antiguas
- **WHEN** una respuesta no incluye `explicacion` o algún eje viene sin datos
- **THEN** la tarjeta se sigue pintando con la información existente y no muestra indicadores vacíos ni errores.

#### Scenario: Escape y accesibilidad
- **WHEN** se pintan textos de la explicación en el navegador
- **THEN** todo contenido dinámico se escapa con `esc()`, el texto del estado acompaña al color, y los estilos respetan `:focus-visible`, el contraste y el diseño responsive de la marca.
