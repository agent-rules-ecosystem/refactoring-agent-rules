8# Comandos del Core ($-commands)

Cuando el usuario escribe un comando con prefijo `$`, el agente lo reconoce como instrucción explícita y ejecuta el protocolo correspondiente **inmediatamente**, sin esperar bootstrap automático.

> Propósito: compensar los casos donde el bootstrap automático fue incompleto o no se disparó.

---

## Referencia rápida

| Comando | Acción |
|---|---|
| `$boot` | Bootstrap completo del proyecto |
| `$status` | Mostrar estado actual en resumen |
| `$work [descripción]` | Registrar nueva tarea/bug |
| `$archi` | Actualizar arquitectura viva (diagramas Mermaid y conexiones) |
| `$learn [texto]` | Registrar aprendizaje general candidato en `overview/learning.md` |
| `$learnagnostico [texto]` | Abstraer a términos genéricos antes de registrar |
| `$learnskill [skill] [texto]` | Registrar propuesta de mejora para una skill en `overview/learning.md` |
| `$revlearnskill` | Clasificar propuestas `[nombre-skill]` en el governing repo (`*-agent-rules`) |
| `$laconico` | Activar o reforzar el Modo Lacónico (por defecto) |
| `$modo:detallado` | Activar explicaciones técnicas paso a paso sin relleno |
| `$pr-check` | Escanear PRs abiertas en GitHub, reportar desfase sin mutar y mapear zonas bloqueadas en `overview/pr_map.md` |
| `$sync-base` | Verificar árbol limpio, detectar colisiones locales y sincronizar con rama base previa confirmación |
| `$refactor-plan` | Proponer el siguiente lote seguro (Leaf-First) según `deuda_tecnica.md` y `pr_map.md` |
| `$refactor-safe [id \| ruta]` | Ejecutar refactorización acotada tras pasar PR Collision Gate y gate de frescura |
| `$refactor-auto` | Pipeline completo (`$sync-base` → `$pr-check` → `$refactor-plan` → `$refactor-safe` → commit), pausa antes de push/PR |
| `$refactor-batch [n \| ids]` | Ejecutar 2–8 candidatos `🟢 libre` disjuntos (sujeto a capacidad de recursos y revisión) en ramas/worktrees aislados con paralelismo asimétrico |
| `$close` | Protocolo de cierre de sesión con sincronización automática de rastreadores |

---

## Definición de cada comando

### `$boot`

Dispara el bootstrap completo. Equivalente a **"ejecuta .agents"** pero más corto.

Pasos que el agente debe ejecutar:
0. Verificar que exista `.git/` (en proyectos limpios o ZIP sin control de versiones, ejecutar `git init` antes de intentar vincular submódulos `.agents` o `.skill/*`) y correr `git submodule status` para verificar integridad de submódulos.
1. Leer `core/path_map.md`, `core/communication.md`, `core/brain.md`, `core/commands.md`.
2. **Scaffold incremental desde templates**: Comparar la estructura de `templates/` con `overview/`. Por cada archivo o subdirectorio presente en `templates/` que no exista en `overview/`, crearlo copiando el contenido de la plantilla correspondiente. Este paso aplica tanto a proyectos nuevos (sin `overview/`) como a proyectos existentes donde el ecosistema ha evolucionado y agregado nuevas estructuras canónicas. **No sobreescribir** archivos que ya existan en `overview/`. **Excepciones**: (a) archivos de ejemplo/placeholder (`architecture/modules/principal.md`, `workflows/flujo_ejemplo.md`, `sesion_YYYY-MM-DD.md`, `contexto_dominio.md`) solo se copian si el subdirectorio destino está vacío o ausente; (b) no recrear `modules/<x>.md` si ya existe su carpeta atómica `modules/<x>/`; (c) excluir plantillas cuyo destino no es `overview/` (ver `core/path_map.md`).
3. Cargar archivos de control según el **Protocolo de Carga de Contexto en 3 Capas** (`core/brain.md`): primero **Capa 1** (`overview/session.md`, `overview/work.md`), y cargar **Capa 2** (`tasks.md`, `pendientes.md`, `deuda_tecnica.md`) en el Paso 10 (`work_review.md`) o bajo demanda por categoría.
4. Evaluar `Agente:` y `Modo:` en `overview/session.md`: si `Agente:` difiere del modelo actual → activar protocolo `## Handoff de Agente` de `brain.md`. El modo por defecto es `laconico` (solo cambiar a `detallado` si `Modo: detallado` está explícito en `session.md`).
5. Alias divergentes: si alias y canónico coexisten con contenido distinto (`tasks.md`/`work.md`, `tracker.md`/`trackers/progress.md`) → flag `[consolidar alias]` en `work.md`. No marcar si uno de los dos es un stub de redirección (contiene solo una nota `Alias consolidado` y un enlace al canónico).
6. `session.md` legado: si faltan `Agente:`, `Modo:`, `## Reanudar` o `## Cambios` → reportar `session legado`. Única edición automática permitida: añadir `Modo: laconico` si solo falta ese campo; el resto se migra solo con confirmación.
7. Auditoría de líneas: listar archivos de código fuente >250L; en monorepos o bundles multi-app, filtrar y agrupar por módulo de negocio antes de sugerir IDs `deuda` en `overview/work/deuda_tecnica.md` (prioridades **Alta**, **Media**, **Baja**), asignándoles inicialmente `Zona PR: ⚪ sin verificar` y recomendando ejecutar `$pr-check` antes de intervenirlos. Excluir autogenerados y artefactos: `build/`, `dist/`, `generated/`, `l10n/generated/`, `*.g.dart`, `*.freezed.dart`, bundles (`bundle.js`, `*.min.*`), lockfiles y dumps de datos; separar tests/HTML/CSS de los módulos fuente.
8. Auditar `overview/learning.md` (Protocolo de 3 Vías — ver `core/learning_protocol.md`): por cada bullet en `## 📌 Propuestas de mejora` evaluar si está ✅ aplicada (promover al `## 📜 Histórico`), ❌ rechazada (viola Filtro Agnóstico → eliminar), ⚠️ en conflicto con regla existente (flag `[conflicto learning: regla X]` en `work.md`) o ⏳ pendiente (conservar). Bullets con etiqueta `- [nombre-skill]` son propuestas para skills: ejecutar `$revlearnskill` en el governing repo cuando aplique.
9. **Verificación y actualización de `overview/commands_project.md` y Salud de Skills**: 
   - En cada `$boot`, el agente escanea los comandos del Core (`.agents/core/commands.md`) y de las skills instaladas (`.skill/*/core/commands.md`). Si el archivo no existe o se detectan diferencias, actualiza `overview/commands_project.md`. Regenerar únicamente dentro de los bloques delimitados `<!-- CORE_START -->…<!-- CORE_END -->` y `<!-- SKILLS_START -->…<!-- SKILLS_END -->`; los comandos propios del proyecto (fuera de los bloques) se preservan.
   - **Auditoría Pasiva de Salud de Skills**: Escanear `.skill/`. Por cada skill instalada, verificar si existe su reporte de auditoría activa en `overview/work/skill/[nombre-skill].md`. Si no existe o tiene >7 días sin actualizar, notificar en el reporte de `$boot` como auditoría recomendada (ej. `⚠️ Skill sin auditar: web-react -> Ejecutar $react:audit`).
10. **Revisión de Trabajo (`work_review.md`)**: Ejecutar los pasos de `.agents/templates/work_review.md` (protocolo) leyendo secuencialmente `tasks.md`, `pendientes.md` y `deuda_tecnica.md` solo para sintetizar (sin retenerlos juntos), y escribir el resultado en `overview/work_review.md` (reporte mutable).
11. Reportar en 5 líneas máximo: agente anterior, nodo activo, tareas pendientes, estado validación, flags (alias/session/líneas/conflicto/skills-pendientes), síntesis de `work_review` y próximo paso. Incluir línea `scaffold:` listando archivos/dirs creados desde templates (o `scaffold: ninguno` si `overview/` ya estaba al día). La línea `scaffold:` es adicional y no cuenta dentro del límite de 5.

---

### `$status`

Mostrar el estado actual del proyecto sin modificar ningún archivo.

El agente debe leer y reportar en formato compacto:
```
Agente activo : [firma]
Nodo activo   : [id de progress.md]
Validación    : [verificado | no verificado | no aplica]
Tareas abiertas: [IDs y resumen de work.md con estado ≠ superseded]
Próximo paso  : [## Reanudar de session.md]
```

---

### `$work [descripción]`

Registrar una nueva tarea o bug en el sistema de trabajo modular `overview/work/`.

El agente debe:
1. Determinar tipo: `tarea` (mejora/feature), `bug` (comportamiento inesperado) o `deuda`.
2. Generar el próximo ID correlativo (ej. `w4` si el último es `w3`).
3. Registrar en `overview/work/tasks.md`: indicar la tarea a iniciar, clasificarla (`problema`, `mejora`, `refactor`) y redactar hipótesis/soluciones planteadas.
4. Agregar fila en el índice maestro `overview/work.md` con el ID, tipo y estado `pendiente`.
5. **Sincronización Automática y Mapeo Incremental**: Actualizar automáticamente de forma simultánea todos los archivos de control en `overview/` (`pendientes.md`, `deuda_tecnica.md`, `tasks.md`, `session.md`, `work_review.md`, `work.md` y `architecture.md`), mapeando únicamente los nodos (pantallas, clases, providers, repos) que la tarea concretamente va a tocar (sin sweep completo del repo) y sin requerir recordatorio manual del usuario.
6. Si es un bug: agregar entrada vacía en `## 📋 Historial de Intentos` en `work.md` con header `### [ID] [descripción]`.
7. **Feature-Stream / Code-to-Spec Hook**: Si el proyecto mantiene especificaciones o contratos (`specs/`, `overview/architecture/core/contracts.md`), propagar los cambios funcionales o de interfaz a la spec/contrato en el mismo ciclo para evitar deriva documental.
8. **Traslado físico al resolver**: Al resolver un ítem proveniente de `pendientes.md` o `deuda_tecnica.md` durante `$work`, mover físicamente su fila a `## ✅ Completados (Historial)` y actualizar `work.md`, retirándola de la tabla activa.
9. Confirmar: `Registrado como [ID] en work.md, mapeado en architecture.md y sincronizado automáticamente en overview/ (tasks, session, pendientes, deuda).`
10. **Ejecución continua (con excepción PR Collision Gate)**: El registro preventivo en `$work` es una salvaguarda anti-desconexión; el agente debe continuar de inmediato con la ejecución técnica de la tarea en el mismo turno sin detenerse. **Excepción obligatoria**: si la tarea es de tipo `refactor` o `deuda`, validar primero el **PR Collision Gate** (`knowledge/pr_collision_protocol.md`); si el objetivo está `🔴 bloqueado`, detener la edición, registrar el bloqueo y proponer un candidato `🟢 libre`.

Ejemplo de uso:
```
$work bug: el menú lateral no cierra tras navegar a una subruta
```

---

### `$archi`

Protocolo dedicado exclusivamente a auditar, modularizar y mantener la arquitectura del proyecto conforme al **Agent Architecture Standard (`ARCHITECTURE_STANDARD.md`)**.

El agente debe:
0. **Detección de archivo plano legado**: Si existe `overview/architecture.md` como archivo único (no carpeta), leerlo íntegramente como fuente de referencia. Usarlo para extraer diagramas, capas y módulos ya documentados antes de generar los subdocumentos. **No eliminarlo** hasta que la migración esté verificada.
1. Escanear exhaustivamente la estructura completa del proyecto, módulos y rutas.
2. Mantener `overview/architecture.md` como **Índice Raíz Hub & Spoke** (< 200L): diagrama Mermaid de alto nivel de capas, tabla de capas del sistema e hipervínculos a los subdocumentos en `overview/architecture/`. Si proviene de migración del archivo plano legado, extraer solo el contenido de alto nivel y mover los detalles técnicos a los subdocumentos.
3. Crear o actualizar los subdocumentos en `overview/architecture/` extrayendo o refinando el contenido del archivo plano legado (si existía):
   - `overview/architecture/routes_map.md` (Mapa global de enrutamiento y navegación).
   - `overview/architecture/core/data_flow.md` (Estado global, sync y persistencia).
   - `overview/architecture/core/import_rules.md` (Reglas de importación por nivel de capa).
   - `overview/architecture/modules/<modulo>.md` (Subdocumento por cada módulo que supere 2 diagramas Mermaid o 5 componentes/pantallas).
4. **Auditoría de Regla Atómica de Escala**: Por cada `overview/architecture/modules/<modulo>.md` existente, verificar si cubre más de un dominio de decisión (señal: el agente necesita leerlo completo para responder algo específico). Si se detecta, convertirlo en carpeta `overview/architecture/modules/<modulo>/` aplicando la Plantilla Canónica 3 de `ARCHITECTURE_STANDARD.md`: crear `<modulo>.md` como índice (< 150L) y subdocumentos atómicos por cada dominio identificado. **No anticipar subdivisiones futuras**: solo actuar cuando la señal es evidente en el módulo actual.
5. Confirmar: `Arquitectura viva actualizada conforme a ARCHITECTURE_STANDARD.md (Índice Raíz overview/architecture.md + Subdocumentos en overview/architecture/).`

Ejemplo de uso:
```
$archi
```

---

### `$learn [texto]`

Registrar un aprendizaje general candidato en `overview/learning.md`.

El agente debe:
1. Validar el texto con el **Filtro Agnóstico** (`brain.md`): rechazar código específico, snippets de UI o comandos CLI rígidos. Si contiene código o comandos, abstraer a regla o proceso de diagnóstico agnóstico.
2. Agregar bajo `## 📌 Propuestas de mejora` en `overview/learning.md` un bullet sin etiqueta de skill.
3. Si el archivo no existe, crearlo desde `templates/learning.md`.
4. **NUNCA** modificar `.agents/` ni `.skill/`. Solo registrar en `overview/`.
5. Confirmar: `Aprendizaje registrado en overview/learning.md.`

> Ver protocolo completo en `core/learning_protocol.md`.

Ejemplo de uso:
```
$learn Inicializar el enrutador fuera del ciclo de renderizado para evitar reinstanciaciones
```


---

### `$learnagnostico [texto]`

Abstraer un aprendizaje candidato descontextualizando el proyecto antes de registrar.

El agente debe:
1. Sustituir nombres propios de app/módulo/ruta y términos específicos de negocio (ej. joyas, mascotas, inventarios) por términos genéricos de arquitectura agnósticos (entidad, procesamiento, capa, destino, persistencia, navegación, etc.).
2. Eliminar IDs de negocio, pantallas concretas y paths de proyecto.
3. Aplicar **Filtro Agnóstico** (`brain.md`) al texto resultante.
4. Registrar el bullet abstraído en `overview/learning.md` bajo `## 📌 Propuestas de mejora` (crear desde plantilla si falta).
5. Confirmar: `Aprendizaje agnóstico registrado.` + mostrar una línea con el texto final.

Ejemplo:
```
$learnagnostico En MóduloX el flujo Entrada→Inventario→Salida debe documentarse aparte de architecture
```
→ bullet: `Documentar flujos de dominio (origen → procesamiento → destino) en overview/workflows/, no en architecture.md.`

---

### `$laconico`

Activa o refuerza el **Modo Lacónico** (estilo operativo por defecto en `core/communication.md`): respuestas ultra breves, directas, sin prosa ni clichés, usando flechas (`A -> B`) y referencias `[archivo#L10-L15]`. Actualiza `Modo: laconico` en `overview/session.md`.

---

### `$modo:detallado`

Conmuta temporalmente a **Modo Detallado**: habilita explicaciones técnicas paso a paso cuando la complejidad lo requiera, manteniendo tono sobrio, analítico, cero clichés y cero adulación. Actualiza `Modo: detallado` en `overview/session.md`. Para volver al modo breve, ejecutar `$laconico`.

---

### `$close`

Protocolo de cierre de sesión. Es **regla obligatoria** la **sincronización automática y simultánea** de todos los archivos de control en `overview/` (`pendientes.md`, `deuda_tecnica.md`, `tasks.md`, `session.md`, `work_review.md`, `work.md` y `architecture.md`) sin requerir recordatorio manual por parte del usuario.

El agente debe:
1. Ejecutar suite de linters/tests según el lenguaje o framework del proyecto, aplicando el **gate de recursos** en monorepos grandes (auditar RAM/swap/disco; si hay riesgo de OOM, correr tests/linters acotados al módulo + checks rápidos y delegar la suite global al CI remoto). Tests ausentes → `no aplica`; presentes y no corridos/fallidos → `no verificado` + motivo. Aplicar la misma regla a cualquier checklist o verificación contextual: registrar explícitamente como **omitidas** (con motivo) las comprobaciones no ejecutables, sin contarlas jamás como aprobadas. Si la tarea involucra refactorización o modularización → verificar checklist de `.agents/knowledge/small_batch_refactoring.md`.
2. Registrar ítems o tareas secundarias identificadas durante la ejecución en `overview/work/pendientes.md`.
3. Actualizar índice maestro `overview/work.md` con cambios de la sesión, retirar cualquier ítem/deuda resuelta inmediatamente de las tablas activas y trasladarlo a `## ✅ Completados (Historial)` en `work.md`, `deuda_tecnica.md` y `pendientes.md` conservando su ID.
4. Sincronizar simultáneamente todos los archivos de control en `overview/` (`session.md`, `work.md`, `tasks.md`, `pendientes.md`, `deuda_tecnica.md`, `work_review.md` y `architecture.md`).
5. Actualizar `overview/session.md`:
   - Registrar `Agente:` con firma propia.
   - Completar `## Cambios` con lo trabajado.
   - Completar `## Reanudar` con el siguiente nodo y contexto crítico.
6. Actualizar `overview/trackers/progress.md`.
7. Si hay sesiones antiguas irrelevantes → archivar en `overview/history/`.
8. Si hay mejora candidata identificada → agregar a `overview/learning.md`.
9. Reportar: `Sesión cerrada con sincronización automática de rastreadores. Próximo: [nodo]. Estado: [verificado/no verificado/no aplica].`

---

### `$pr-check`

Ejecuta el **Protocolo de Colisión y Detección de Cambios** (`knowledge/pr_collision_protocol.md`).

El agente debe:
1. Sincronizar referencias de la rama base (`upstream` si es fork, si no `origin`) en modo solo lectura (`fetch`) sin mutar el working tree, y reportar el desfase de commits respecto a la rama base (`upstream/<base>` o `origin/<base>`).
2. Auditar las **4 señales de actividad**: PRs abiertas (incluyendo `draft`), commits recientes en la rama base, issues abiertos relacionados y archivos calientes (*hotspots*). Si no hay acceso a API/CLI de GitHub, reportar `PR Check: parcial (sin acceso a PRs/Issues)` y auditar historial/ramas locales.
3. Actualizar `overview/pr_map.md` (crearlo desde `templates/pr_map.md` si falta) con el desfase base, la tabla `Archivo | Actividad | Riesgo de interferencia` y las rutas bloqueadas.
4. Cruzar las rutas contra `overview/work/deuda_tecnica.md` y actualizar la columna `Zona PR` (`🟢 libre | 🟡 adyacente | 🔴 bloqueado (PR #N)`).
5. Reportar en máximo 5 líneas: total PRs abiertas, desfase respecto a rama base, zonas bloqueadas, ítems de deuda libres y fecha de verificación.

---

### `$sync-base`

Sincroniza la rama actual con la rama base (`upstream/<base>` o `origin/<base>`) de forma segura.

El agente debe:
1. Verificar árbol de trabajo limpio (`git status --porcelain`). Si hay cambios sin confirmar, detenerse y pedir commit o respaldo antes de continuar.
2. Actualizar referencias remotas (`fetch`) y detectar colisiones contra archivos modificados localmente (`git log HEAD..<remoto>/<base> -- <archivos>`).
3. Mostrar resumen de commits entrantes y colisiones detectadas, y **pedir confirmación explícita** antes de mutar la rama (`merge`/`rebase`) o ejecutar `push`.

---

### `$refactor-plan`

Genera un plan de modularización seguro aplicando `knowledge/tech_debt_triage.md` y `knowledge/modularization_strategy.md`.

El agente debe:
1. Verificar que `overview/pr_map.md` esté actualizado (si tiene >24h o no existe, ejecutar `$pr-check` primero).
2. Leer `overview/work/deuda_tecnica.md` y `overview/architecture.md`.
3. Filtrar los ítems activos cuya `Zona PR` sea `🟢 libre` (o `🟡 adyacente` sin cambio de firma pública) y aplicar priorización **Bottom-Up / Leaf-First**: ordenar por mayor profundidad / bajo *fan-in* y banda de tamaño ascendente (`300–900L` divisible en 2–4 módulos `<250L`, antes de `900–2500L` y monolitos `>2500L`), priorizando PRs pequeños y de bajo riesgo.
4. Proponer los 1–3 candidatos inmediatos más seguros en formato compacto, indicando qué ítems de prioridad Alta quedaron pospuestos por colisión con PRs activas o por tamaño/acoplamiento.

---

### `$refactor-safe [id-deuda | ruta]`

Ejecuta un lote pequeño de refactorización o modularización siguiendo las fases de `knowledge/refactoring_workflow.md` y cumpliendo `knowledge/small_batch_refactoring.md`.

El agente debe:
1. **PR Collision Gate y Frescura**: Verificar `Zona PR` del objetivo en `overview/pr_map.md` (o correr `$pr-check` si no está verificado). Si es `🔴 bloqueado`, **abortar ejecución**, actualizar `deuda_tecnica.md` con `(PR #N)` y sugerir el siguiente candidato `🟢 libre` de `$refactor-plan`. Verificar **gate de frescura**: si la rama está desfasada respecto a `upstream/<base>`/`origin/<base>`, ejecutar `$sync-base` antes de editar. En refactors medianos/grandes o módulos con tráfico activo, verificar si el repo soporta reserva formal (*pre-claim*: issue + `/claim` o draft PR temprano).
2. **Registrar `$work`**: Crear/activar tarea de tipo `refactor` en `overview/work.md` y `overview/work/tasks.md`.
3. **Baseline y Gate de Recursos**: Auditar RAM/swap/disco disponibles antes de correr validaciones globales en monorepos grandes; si hay riesgo de OOM, ejecutar tests/linters acotados al módulo afectado + checks rápidos de repositorio y delegar la suite global al CI remoto (reportándola como omitida).
4. **Ejecución estructural pura**: Aplicar cambios acotados sin mezclar features ni fixes funcionales (`One topic per PR`). Si un refactor validado se pospone para priorizar un lote menor, respaldar los archivos generados en `overview/stash/<ID>/` antes de revertir el árbol.
5. **Verificación y cierre de lote**: Re-ejecutar tests/linters (respetando el gate de recursos), ejecutar checks de arquitectura/deuda indexados por ruta de archivo (actualizando rutas movidas y conservando sus métricas/baselines), actualizar `overview/architecture.md` si cambiaron fronteras/módulos y mover el ítem resuelto a `## ✅ Completados (Historial)` en `overview/work/deuda_tecnica.md`.

---

### `$refactor-auto`

Pipeline de un solo disparo para ejecutar el siguiente lote seguro de refactorización de punta a punta sin empujar cambios remotos automáticamente.

El agente debe encadenar:
1. `$sync-base` (confirmando si hay mutación) + verificar/crear rama limpia dedicada.
2. `$pr-check` (actualizar `overview/pr_map.md` y `deuda_tecnica.md`).
3. `$refactor-plan` (priorización *Bottom-Up / Leaf-First*) → seleccionar candidato `#1` `🟢 libre`.
4. `$refactor-safe` sobre el candidato `#1` (incluyendo *pre-claim* si aplica y gate de recursos).
5. Validación acotada (o global según gate de recursos) y `commit` limpio.
6. **Pausa obligatoria antes de `push`/PR**: detenerse, pedir confirmación explícita al usuario y entregar título y cuerpo de PR listos para usar.

---

### `$refactor-batch [n | ids]`

Ejecuta múltiples refactors independientes en paralelo mediante ramas/worktrees aislados o subagentes aplicando **paralelismo asimétrico**.

El agente debe:
1. Seleccionar un lote pequeño de **2–8 candidatos `🟢 libre` disjuntos** (sin archivos compartidos, sujeto a capacidad de recursos y revisión) desde `$refactor-plan`.
2. **Paralelizar la edición**: delegar o ejecutar las modificaciones estructurales en ramas/worktrees aislados (un tema por rama/PR).
3. **Serializar compilación y validación**: ejecutar builds, linters y tests de forma secuencial compartiendo la caché de build (para evitar OOM y contención de recursos), aplicando el gate de recursos y la verificación de registros indexados por ruta en cada lote.
4. **Pausa antes de `push`/PR**: confirmar con el usuario antes de empujar ramas o abrir los 2–8 PRs simultáneos.

---

## Reglas de parsing

- El prefijo `$` debe ser el **primer carácter** del mensaje o estar en línea propia para ser reconocido como comando.
- Si el `$`-comando va acompañado de texto adicional (ej. `$learn texto aquí`), el texto después del comando es el argumento.
- Si el argumento falta donde es requerido, el agente debe pedirlo en una sola línea.
- Los comandos son **case-insensitive**: `$Boot`, `$BOOT` y `$boot` son equivalentes.
- Si el agente no reconoce el comando, responder: `Comando desconocido. Disponibles: $boot $status $work $archi $pr-check $sync-base $refactor-plan $refactor-safe $refactor-auto $refactor-batch $learn $learnagnostico $learnskill $revlearnskill $laconico $modo:detallado $close`.
