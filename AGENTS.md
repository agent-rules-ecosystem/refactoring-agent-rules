---
name: refactoring-agent-rules
description: Governance standard for collision-free code refactoring, incremental modularization, active PR awareness, and technical debt tracking within the Agent-Rules-Ecosystem.
---

# Refactoring Agent Rules Standard

## Bootstrap obligatorio

Antes de responder o editar, leer y cumplir:

1. `.agents/core/communication.md` ← **primero siempre; rige todo lo que sigue**
2. `.agents/core/path_map.md`
3. `.agents/core/brain.md`
4. `.agents/core/commands.md`

**Triggers de arranque** — las siguientes frases o condiciones disparan el protocolo completo (discovery + `overview/` + mapeo de archivos):

- **"ejecuta .agents"** (o "corre .agents", "bootstrap .agents") → dispara además el Protocolo de Auditoría de Learning definido en `brain.md`.
- "nuevo proyecto" / "inicializar" / "bootstrap" / "empieza" en el primer mensaje.
- Ausencia de `overview/session.md` al comenzar cualquier tarea de código.
- Primer mensaje de conversación cuando el proyecto tiene `.agents/` pero no `overview/`.
- Cualquier mensaje que comience con `$` → reconocer como $-comando según `core/commands.md` y ejecutar el protocolo correspondiente.

Para cualquier tarea que inspeccione o cambie código del proyecto, cargar el estado siguiendo el **Protocolo de Carga de Contexto en 3 Capas** (`core/brain.md`): iniciar con **Capa 1** (`overview/session.md` y `overview/work.md`) y cargar **Capa 2/3** (`overview/work/tasks.md`, `overview/work/deuda_tecnica.md`, `overview/work/pendientes.md`, `overview/pr_map.md`, `overview/trackers/progress.md`, `overview/architecture/` o `overview/work/skill/`) solo según lo exija la tarea o `work_review.md`. Es obligatorio sincronizar automáticamente de forma simultánea los archivos de control afectados en `overview/` (`work.md`, `tasks.md`, `session.md`, `pendientes.md`, `deuda_tecnica.md`, `pr_map.md`, `work_review.md` y `architecture.md`) durante `$work`, `$refactor` y `$close`, sin requerir recordatorios manuales del usuario.

## Regla de Oro del Dominio: PR Collision Gate

Antes de ejecutar **cualquier** refactorización, modularización o limpieza de deuda técnica (`$work` de tipo refactor/deuda o `$refactor`), seguir el flujo operativo de `knowledge/refactoring_workflow.md` respetando estos controles:

1. **Verificar frescura y PRs abiertas** aplicando `knowledge/pr_collision_protocol.md` (Fases A–B de `$refactor` / `$refactor plan` o revisando `overview/pr_map.md` si fue actualizado en la sesión actual).
2. **Bloquear zonas en vuelo**: Si los archivos o el módulo objetivo están siendo modificados por una PR abierta de otro desarrollador (`🔴 bloqueado`), **detener el refactor sobre esa zona**, registrar/actualizar el bloqueo en `overview/work/deuda_tecnica.md` y proponer una alternativa en zona `🟢 libre`.
3. **Lotes pequeños y puros (`One topic per PR`)**: Nunca mezclar refactorización estructural con fixes funcionales de issues o features en el mismo PR/ciclo (`knowledge/small_batch_refactoring.md`). Si un refactor validado se pospone, resguardar los cambios en `overview/stash/<ID>/`.

Las reglas globales viven solo en `.agents/`. **Inviolabilidad estricta de `.agents/`**: Nunca modificar directamente archivos de gobernanza o comandos en `.agents/` desde un proyecto local. Todos los aprendizajes candidatos deben plasmarse únicamente en `overview/learning.md` bajo `## 📌 Propuestas de mejora`. Si el agente no descubre `.agents/AGENTS.md`, instalar adaptador mínimo desde `.agents/adapters/`; nunca duplicar reglas. Al editar este repositorio oficial directamente, usar rutas locales equivalentes (`core/`, `templates/`, `knowledge/`, etc.).

## Estado local versionado

Crear `overview/` desde `.agents/templates/` al iniciar proyecto. Al inicio y cierre, cargar/actualizar automáticamente de forma simultánea todos los rastreadores:

- `overview/session.md`
- `overview/work.md` (índice maestro)
- `overview/work/tasks.md` (tarea activa: tipo, solución/rutas)
- `overview/work/pendientes.md` (seguimiento al cerrar)
- `overview/work/deuda_tecnica.md` (deuda ordenada por prioridad Alta, Media y Baja, con columna `Zona PR`)
- `overview/pr_map.md` (mapa de PRs abiertas, desfase base y archivos/módulos en vuelo)
- `overview/stash/<ID>/` (respaldo de lotes validados pospuestos antes de revertir)
- `overview/work_review.md` (reporte mutable del `$boot`; el protocolo vive en `.agents/templates/work_review.md`)
- `overview/workflows/` (guías por flujo con terminología 100% agnóstica)
- `overview/trackers/progress.md`
- `overview/architecture.md` y `overview/architecture/` cuando aplique (actualizable vía `$archi` con diagramas Mermaid)
- `overview/context/` para archivos de contexto general no mapeables
- `overview/learning.md` cuando surja mejora candidata (propuestas al core)

`overview/history/` conserva sesiones antiguas. Cambios a reglas globales solo ocurren en repositorio oficial con aprobación del propietario.
