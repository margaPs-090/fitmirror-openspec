---
name: revision-calidad
description: Pruebas manuales y revisión de seguridad de FitMirror AI. Úsala al verificar un cambio.
---
# Revisión
1. `docker compose up --build -d` y comprobar http://localhost:8000/api/salud.
2. Probar cada escenario de la spec, también los errores (404, 409, 422).
3. Seguridad: entradas validadas, texto escapado con esc() (XSS), sin secretos en el repo.
4. La API no tiene autenticación: anótalo como límite conocido, no lo ocultes.
5. Interfaz en móvil y escritorio. Si no pudiste probar algo, dilo.
