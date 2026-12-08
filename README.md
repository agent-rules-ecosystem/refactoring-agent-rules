# 🧹 Refactoring Agent Rules

**Cerebro operativo centralizado para agentes de IA enfocado en modularización incremental, limpieza de código y reducción segura de deuda técnica en repositorios activos.**

Diseñado para equipos donde múltiples desarrolladores trabajan en paralelo: antes de refactorizar o modularizar cualquier sección, el agente verifica las **Pull Requests abiertas en GitHub** para evitar colisiones, bloqueos y conflictos de merge, ejecutando mejoras solo sobre zonas seguras.

Se instala como submódulo de Git en `.agents/`.

---

## 📌 Pilares de Gobernanza

1. **🚦 PR Collision Gate (Cero Colisiones)**: Antes de refactorizar cualquier módulo, el agente inspecciona las PRs abiertas y marca archivos/carpetas en vuelo como zona bloqueada.
2. **🧩 Modularización Incremental (Repos Avanzados)**: Descomposición progresiva sin frenar features ni mezclar refactors estructurales con cambios funcionales.
3. **📊 Deuda Técnica Priorizada por Riesgo**: Triaje en `overview/work/deuda_tecnica.md` cruzando impacto, acoplamiento y estado de PRs activas (`🟢 libre | 🟡 adyacente | 🔴 bloqueado`).
4. **⚡ Modo Lacónico & Token Saver**: Respuestas ultra-concisas con referencias exactas de archivo y línea.
5. **🔄 Sincronización Automática de Rastreadores**: Actualización de archivos `overview/` en `$work`, `$refactor-safe` y `$close`.
6. **🗺️ Arquitectura Viva (`$archi`)**: Mapa de módulos y fronteras en diagramas Mermaid para guiar la modularización.
7. **🛡️ Escudo Anti-parches & Inviolabilidad de `.agents/`**: Reglas 100% agnósticas al stack; nunca se modifica `.agents/` desde un proyecto local.

---

## ⚡ $-Comandos

### Comandos Base del Ecosistema
| Comando | Descripción |
|---|---|
| `$boot` | Bootstrap completo: reglas, `overview/`, auditoría de líneas (>250L) y handoff de agente. |
| `$status` | Estado activo en 5 líneas. |
| `$work [descripción]` | Registra tarea/bug/deuda y sincroniza rastreadores. |
| `$archi` | Actualiza diagramas Mermaid de módulos y fronteras en `overview/architecture.md`. |
| `$learn [texto]` | Registra propuesta candidata con Filtro Agnóstico. |
| `$close` | Cierre de sesión y sincronización final. |

### Comandos Especializados de Refactorización
| Comando | Descripción |
|---|---|
| `$pr-check` | Escanea PRs abiertas en GitHub, mapea archivos en vuelo y actualiza `overview/pr_map.md` con semáforo de colisiones. |
| `$refactor-plan` | Cruza `deuda_tecnica.md` + `pr_map.md` + `architecture.md` y propone el siguiente lote seguro de modularización. |
| `$refactor-safe [id \| ruta]` | Ejecuta un refactor acotado tras pasar el PR Collision Gate, valida tests y actualiza `deuda_tecnica.md`. |

---

## ⚡ Quick Start

**1. Instala la gobernanza en tu proyecto**
```bash
git submodule add https://github.com/Agent-Rules-Ecosystem/refactoring-agent-rules.git .agents
```

**2. Inicia el agente**
```text
$boot
```

**3. Verifica PRs activas antes de tocar código**
```text
$pr-check
```

**4. Planifica o ejecuta un refactor seguro**
```text
$refactor-plan
```
