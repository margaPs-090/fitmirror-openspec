---
name: coordinacion-openspec
description: Cómo repartir las fases de OpenSpec entre los agentes. Úsala al coordinar cualquier cambio.
---
# Coordinación
| Fase | Agente | Skill openspec |
|---|---|---|
| Explorar | arquitecto | openspec-explore |
| Proponer | arquitecto | openspec-propose |
| Implementar | backend y luego frontend | openspec-apply-change |
| Verificar | revisor | openspec-verify-change |
| Archivar | revisor | openspec-archive-change |

- No pases de fase con fallos o tareas sin marcar.
- Si el revisor encuentra errores, devuélvelos a backend o frontend y vuelve a verificar.
