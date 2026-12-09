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
| `$learn [texto \| @skill texto]` | Abstraer a formato agnóstico y registrar aprendizaje en `overview/learning.md` (`@skill` para skills) |
| `$modo [laconico \| detallado]` | Conmutar modo de comunicación (`laconico` por defecto, `detallado` paso a paso sin relleno) |
| `$refactor [plan \| <id\|ruta> \| batch [n]]` | Pipeline autónomo por defecto (`auto`: sync-base → pr-check → plan Leaf-First → refactor #1 → commit, pausa antes de push/PR); submodos: `plan`, `<id\|ruta>`, `batch` |
| `$close` | Protocolo de cierre de sesión con sincronización de rastreadores |

<!-- CORE_END -->

---

<!-- SKILLS_START -->
<!-- Las secciones de skills se agregan automáticamente durante $boot si hay submódulos en .skill/ -->
<!-- SKILLS_END -->

## 🛠️ Comandos propios del proyecto

<!-- Preservado en cada $boot: no se sobrescribe -->
