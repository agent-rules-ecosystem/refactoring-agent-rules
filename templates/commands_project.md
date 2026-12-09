# ⚡ Comandos Disponibles en Este Proyecto

> **Generado automáticamente durante `$boot`.**
> Este archivo es una **copia de referencia** — regenerar solo dentro de los bloques delimitados `CORE`/`SKILLS`; los comandos propios van fuera de ellos.
> Fuente de verdad: `.agents/core/commands.md` y `.skill/[nombre-skill]/core/commands.md`.

---

## 🧠 Comandos del Core (`.agents/`)
<!-- CORE_START -->

| Comando | Acción |
|---|---|
| `$boot` | Bootstrap completo del proyecto |
| `$status` | Mostrar estado actual en resumen |
| `$work [descripción]` | Registrar nueva tarea o bug |
| `$archi` | Actualizar arquitectura viva (diagramas Mermaid) |
| `$learn [texto]` | Registrar aprendizaje general en `overview/learning.md` |
| `$learnagnostico [texto]` | Abstraer a términos genéricos antes de registrar |
| `$learnskill [skill] [texto]` | Registrar propuesta de mejora para una skill en `overview/learning.md` |
| `$revlearnskill` | Clasificar propuestas `[nombre-skill]` en el governing repo (`*-agent-rules`) |
| `$laconico` | Activar o reforzar el Modo Lacónico (por defecto) |
| `$modo:detallado` | Activar explicaciones técnicas paso a paso sin relleno |
| `$pr-check` | Escanear PRs abiertas, reportar desfase sin mutar y actualizar `overview/pr_map.md` |
| `$sync-base` | Verificar árbol limpio, colisiones locales y sincronizar con rama base previa confirmación |
| `$refactor-plan` | Proponer el siguiente lote seguro (Leaf-First) según `deuda_tecnica.md` y `pr_map.md` |
| `$refactor-safe [id \| ruta]` | Ejecutar refactorización acotada tras pasar PR Collision Gate y gate de frescura |
| `$refactor-auto` | Pipeline completo (`$sync-base` → `$pr-check` → `$refactor-plan` → `$refactor-safe` → commit), pausa antes de push/PR |
| `$refactor-batch [n \| ids]` | Ejecutar 2–8 candidatos `🟢 libre` disjuntos (sujeto a capacidad de recursos y revisión) con edición paralela y validación serializada |
| `$close` | Protocolo de cierre de sesión con sincronización de rastreadores |

<!-- CORE_END -->

---

<!-- SKILLS_START -->
<!-- Las secciones de skills se agregan automáticamente durante $boot si hay submódulos en .skill/ -->
<!-- SKILLS_END -->

## 🛠️ Comandos propios del proyecto

<!-- Preservado en cada $boot: no se sobrescribe -->
