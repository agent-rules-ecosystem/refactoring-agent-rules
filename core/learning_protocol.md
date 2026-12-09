# 📋 Protocolo de Aprendizaje Inmutable

## 🔒 Principio de Inviolabilidad Absoluta

> **REGLA MÁXIMA DEL ECOSISTEMA — INVIOLABLE:**
> Ningún agente ni proyecto cliente puede **jamás** modificar, editar, reemplazar o sobrescribir archivos dentro de `.agents/` ni `.skill/`.
>
> - `.agents/` → Repositorio de gobernanza de **solo lectura** para el proyecto cliente.
> - `.skill/` → Skills instaladas como submódulos Git de **solo lectura** para el proyecto cliente.
> - **Congelamiento de submódulos**: Mantener `*-agent-rules` y `*-agent-skill` en los commits fijados por el repositorio padre; no actualizarlos ni atenderlos localmente desde el proyecto cliente.
>
> **Todo flujo de aprendizaje, propuesta o mejora generada por el agente o por la ejecución de skills debe registrarse EXCLUSIVAMENTE en `overview/learning.md` del proyecto.** Nunca en `.agents/` ni en `.skill/`.

---

## ⚡ Comando del Protocolo de Aprendizaje

### `$learn [texto | @skill texto]`
**Propósito**: Registrar un aprendizaje candidato en `overview/learning.md` aplicando **siempre** abstracción y **Filtro Agnóstico** (tanto para propuestas generales como para skills), **sin tocar `.skill/` ni `.agents/` bajo ninguna circunstancia**.

**Protocolo**:
1. **Descontextualizar y abstraer** (`brain.md`): sustituir nombres propios de app/módulo/ruta, código específico o CLI rígidos por principios arquitectónicos agnósticos.
2. **Enrutamiento**:
   - **Sin `@skill`**: agregar bullet general bajo `## 📌 Propuestas de mejora`.
   - **Con `@nombre-skill` (o `[nombre-skill]`)**: agregar bajo `## 📌 Propuestas de mejora` con la convención `- [nombre-skill] <propuesta agnóstica>`. Distinguir si la skill es transversal o específica de framework para enrutarla al repo canónico correcto.
3. Si `overview/learning.md` no existe, crearlo desde `templates/learning.md`.
4. Confirmar: `Aprendizaje agnóstico registrado en overview/learning.md.`

---

### Auditoría automática en `$boot` (Governing Repo)
**Propósito**: Clasificar las propuestas en `overview/learning.md` (incluyendo bullets `- [nombre-skill]`) automáticamente durante `$boot` del **governing repo** (`*-agent-rules`).

**Todo el resultado de esta revisión queda en `overview/learning.md`. El agente no toca ningún otro repositorio ni submódulo.**

**Protocolo**:
1. Leer `overview/learning.md` del governing repo.
2. Para cada bullet (general o `- [nombre-skill]`) en `## 📌 Propuestas de mejora`:
   - ✅ **Aplicada**: Ya documentada o incorporada → mover a `## 📜 Histórico de mejoras aplicadas` con fecha.
   - ❌ **Rechazada**: Demasiado específica, viola el Filtro Agnóstico o no aplica → eliminar con nota de razón.
   - ⏳ **Pendiente**: Válida y aún no incorporada → conservar en `## 📌 Propuestas de mejora`.

> **Nota**: El agente documenta en `overview/learning.md`. La incorporación física de una mejora a una skill canónica la realiza el **mantenedor del repositorio** en el repo oficial de la skill — no el agente desde el proyecto.

---

## 📁 Estructura Canónica de `overview/learning.md`

```markdown
# 📚 Learning & Propuestas de Mejora

## 📌 Propuestas de mejora

- aprendizaje general agnóstico...
- [i18n-agent-skill] propuesta específica de la skill i18n...
- [monitoring-agent-skill] propuesta específica de monitoring...

## 📜 Histórico de mejoras aplicadas

- [YYYY-MM-DD] [nombre-skill] descripción breve de lo documentado.
```

---

## 🔁 Ciclo de Vida Completo

```mermaid
graph TD
    A["Proyecto Cliente"] -- "$learn [texto | @skill texto]" --> B["overview/learning.md\n## 📌 Propuestas de mejora"]
    B -- "$boot\n(governing repo *-agent-rules)" --> C{"Clasificación"}
    C -- "✅ Aplicada" --> D["overview/learning.md\n## 📜 Histórico de mejoras aplicadas"]
    C -- "❌ Rechazada" --> E["Eliminada con nota de razón"]
    C -- "⏳ Pendiente" --> B
```

> **Todos los nodos terminan en `overview/learning.md`.** El agente nunca escribe en `.agents/` ni en `.skill/`.
