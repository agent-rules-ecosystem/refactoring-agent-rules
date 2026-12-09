# 🧹 Refactoring Agent Rules

**Cerebro operativo centralizado para agentes de IA enfocado en modularización incremental, limpieza de código y reducción segura de deuda técnica en repositorios activos.**

Diseñado para equipos donde múltiples desarrolladores trabajan en paralelo: antes de refactorizar o modularizar cualquier sección, el agente verifica las **Pull Requests abiertas en GitHub** para evitar colisiones, bloqueos y conflictos de merge, ejecutando mejoras solo sobre zonas seguras.

Se instala como submódulo de Git en `.agents/`.

---

## 📌 Pilares de Gobernanza

1. **🚦 PR Collision Gate & Frescura (Cero Colisiones)**: Antes de refactorizar cualquier módulo, el agente inspecciona PRs abiertas, desfase respecto a la rama base y aplica *pre-claim* en repos con alta concurrencia.
2. **🧩 Modularización Incremental (*Leaf-First* & `One topic per PR`)**: Descomposición progresiva de hojas hacia el centro sin mezclar refactors estructurales con fixes funcionales; respaldo de lotes pospuestos en `overview/stash/<ID>/`.
3. **📊 Deuda Técnica Priorizada por Riesgo**: Triaje *Bottom-Up / Leaf-First* en `overview/work/deuda_tecnica.md` cruzando disponibilidad PR (`🟢 libre | 🟡 adyacente | 🔴 bloqueado`), *fan-in* y banda de tamaño ascendente.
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
| `$pr-check` | Escanea PRs abiertas en GitHub, reporta desfase base sin mutar y actualiza `overview/pr_map.md` con semáforo de colisiones. |
| `$sync-base` | Verifica árbol limpio, detecta colisiones contra archivos locales y sincroniza con la rama base previa confirmación. |
| `$refactor-plan` | Cruza `deuda_tecnica.md` + `pr_map.md` + `architecture.md` con priorización *Bottom-Up / Leaf-First* y propone el siguiente lote seguro. |
| `$refactor-safe [id \| ruta]` | Ejecuta un refactor acotado tras pasar PR Collision Gate, gate de frescura y gate de recursos, valida tests y actualiza `deuda_tecnica.md`. |
| `$refactor-auto` | Pipeline de un disparo (`$sync-base` → `$pr-check` → `$refactor-plan` → `$refactor-safe` → commit), deteniéndose antes de `push`/PR para confirmación. |
| `$refactor-batch [n \| ids]` | Ejecuta 2–8 candidatos `🟢 libre` disjuntos (sujeto a capacidad de recursos y revisión) en ramas/worktrees aislados con paralelismo asimétrico (edición paralela, build/validación serializada con caché compartida). |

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
