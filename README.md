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
5. **🔄 Sincronización Automática de Rastreadores**: Actualización de archivos `overview/` en `$work`, `$refactor` y `$close`.
6. **🗺️ Arquitectura Viva (`$archi`)**: Mapa de módulos y fronteras en diagramas Mermaid para guiar la modularización.
7. **🛡️ Escudo Anti-parches & Inviolabilidad de `.agents/`**: Reglas 100% agnósticas al stack; nunca se modifica `.agents/` desde un proyecto local.

---

## ⚡ $-Comandos (8 comandos unificados)

| Comando | Descripción |
|---|---|
| `$boot` | Bootstrap completo: reglas, `overview/`, auditoría de líneas (>250L), revisión de `learning.md` y handoff de agente. |
| `$status` | Estado activo en 5 líneas sin modificar archivos. |
| `$work [descripción]` | Registra y ejecuta tarea/bug/deuda con sincronización automática de rastreadores. |
| `$archi` | Actualiza diagramas Mermaid de módulos y fronteras en `overview/architecture.md`. |
| `$learn [texto \| @skill texto]` | Abstrae siempre con Filtro Agnóstico y registra en `overview/learning.md` (`@skill` para skills). |
| `$modo [laconico \| detallado]` | Conmuta el modo de comunicación (`laconico` por defecto). |
| `$refactor [plan \| <id\|ruta> \| batch [n]]` | **Por defecto (`auto`)**: ejecuta la cadena `sync-base → pr-check → plan Leaf-First → refactor #1 → commit` y pausa antes de `push`/PR. Submodos opcionales: `plan` (solo diagnóstico), `<id\|ruta>` (objetivo puntual), `batch [n]` (2–8 candidatos `🟢 libre` disjuntos con paralelismo asimétrico). |
| `$close` | Cierre de sesión: tests/linters con gate de recursos y sincronización final. |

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

**3. Ejecuta el siguiente refactor seguro en modo autónomo**
```text
$refactor
```

**4. O inspecciona primero el plan sin editar código**
```text
$refactor plan
```
