---
name: arquitectura-fitmirror
description: Límites de arquitectura de FitMirror AI. Úsala al explorar o proponer cambios.
---
# Arquitectura
- Frontend sin framework ni build; Nginx reenvía /api al backend FastAPI; PostgreSQL.
- Define en design.md el contrato de la API (ruta, respuesta, errores) antes de repartir tareas.
- Prefiere no cambiar el esquema; si hace falta, init.sql y models.py a la vez.
- Sin dependencias nuevas salvo que se justifiquen. Indica qué queda fuera de alcance.
