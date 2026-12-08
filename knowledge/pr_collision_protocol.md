# Protocolo de Colisión y Detección de Cambios (`pr_collision_protocol.md`)

> Regla agnóstica para auditar la actividad externa antes de refactorizar o modularizar código en repositorios colaborativos o forks (`origin` / `upstream`).

## 1. Principio Rector

Nunca asumir que un archivo está disponible para refactorización solo porque nadie tiene una PR abierta en ese instante. Antes de intervenir un módulo, evaluar **cuatro señales de actividad** sobre la rama base (`origin/main` o `upstream/main`).

---

## 2. Las 4 Señales de Auditoría de Actividad

| Señal | Qué busca | Riesgo si se ignora |
|---|---|---|
| **Pull Requests abiertas** | Cambios pendientes (ready o draft) sobre los archivos objetivo. | Conflictos directos de merge y retrabajo. |
| **Commits recientes** | Modificaciones recientes en el módulo sobre la rama base. | Intervenir código aún inestable o recién tocado. |
| **Issues abiertos** | Funcionalidades o fixes planificados sobre ese módulo. | Chocar con trabajo en curso aún no publicado como PR. |
| **Historial / Hotspots** | Archivos con alta frecuencia de modificación reciente. | Alta probabilidad de colisión concurrente. |

---

## 3. Clasificación de Zonas (Semáforo de Interferencia)

| Estado | Riesgo | Criterio | Acción permitida |
|---|---|---|---|
| `🟢 libre` | Bajo | Sin PRs abiertas, sin issues activos y sin commits recientes en el módulo. | Apto para `$refactor-safe`. |
| `🟡 adyacente` | Medio | Sin cambios directos en el archivo, pero sí actividad en el mismo directorio, issues relacionados o consumidores directos. | Permitido solo si no cambia firmas públicas ni mueve rutas. |
| `🔴 bloqueado` | Alto | PR abierta (ready/draft) o commits muy recientes modificando el archivo, su test o su interfaz. | **Prohibido refactorizar.** Posponer en `deuda_tecnica.md` con `(PR #N)` o motivo. |

---

## 4. Protocolo de Inspección (`$pr-check`)

1. **Sincronizar referencias en modo solo lectura**: Consultar el remoto principal (`upstream` si es fork, si no `origin`) sin alterar el working tree (`fetch`) y reportar el **desfase de commits** respecto a la rama base (`upstream/<base>` o `origin/<base>`). Para mutar/sincronizar la rama local, usar `$sync-base` (verifica árbol limpio, detecta colisiones en `git log HEAD..<remoto>/<base> -- <archivos>` y pide confirmación antes de mutar/`push`).
2. **Auditar las 4 señales**:
   - Listar PRs abiertas (incluyendo `draft`) y sus archivos modificados.
   - Revisar commits recientes en la rama base y detectar archivos calientes (*hotspots*).
   - Revisar issues abiertos relacionados con los módulos en `overview/work/deuda_tecnica.md`.
3. **Fallback offline**: Si no hay acceso a API/CLI de GitHub, reportar `PR Check: parcial (sin acceso a PRs/Issues)` y auditar al menos historial local y ramas remotas (`git branch -r`, `git log`).
4. **Actualizar `overview/pr_map.md` y `deuda_tecnica.md`**:
   - Completar la tabla de **Auditoría de Actividad** (`Archivo | Actividad | Riesgo de interferencia`) y las rutas bloqueadas en `overview/pr_map.md`.
   - Actualizar la columna `Zona PR` en `overview/work/deuda_tecnica.md`.

---

## 5. Manejo de Colisiones en Vuelo (3 Escenarios)

| Escenario | Situación | Acción obligatoria |
|---|---|---|
| **A. Antes de empezar** | Otro colaborador ya modificó o abrió PR sobre el archivo. | Esperar a que su cambio se integre en la rama base y recién entonces refactorizar sobre la versión actualizada. |
| **B. Durante el trabajo (sin PR)** | Ya estás refactorizando localmente, pero entra un cambio en la rama base. | Sincronizar la rama de refactor con la base (`fetch` + `merge`/`rebase`), revisar archivos afectados y adaptar antes de abrir PR. |
| **C. Ambos con PR abierta** | Tu PR de refactorización y una PR funcional tocan los mismos archivos. | Coordinar con mantenedores/autor para priorizar la PR funcional primero y luego rebasar la reorganización estructural. |

---

## 6. Pre-claim en Repositorios con Alta Concurrencia

En refactors medianos/grandes o módulos con tráfico activo, verificar antes de iniciar `$refactor-safe` si el repositorio soporta reserva formal (issue + `/claim` o draft PR temprano), reduciendo colisiones con otros contribuidores o agentes en paralelo.

---

## 7. Separación Estricta Fix vs Refactor (`One topic per PR`)

Al cruzar `$pr-check` + triaje *Leaf-First* con issues abiertos simples sin colisión, nunca mezclar la corrección funcional del issue con modularización estructural en el mismo PR: enviar el fix mínimo con su test en un PR y, si el archivo lo requiere, ejecutar `$refactor-safe` en un PR separado.
