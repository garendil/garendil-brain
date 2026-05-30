# AGENTS-PROTOCOL — Garendil

> Reglas de colaboración entre agentes. Actualizado cuando el flujo cambia.

---

## Agentes activos

| Agente | Rol | Acceso |
|--------|-----|--------|
| **Perplexity** | Estrategia, decisiones, documentación, prompts para Claude Code | Lee y escribe brain |
| **Claude Code** | Ejecución técnica, código, construcción de features | Lee brain, escribe STATUS.md y repos de código |

---

## Archivos por agente

### Perplexity escribe
- `DECISIONS.md`
- `SESSIONS.md`
- `ROADMAP.md`
- `AGENTS-PROTOCOL.md`
- `ARCHITECTURE.md`

### Claude Code escribe
- `STATUS.md` (único archivo — se sobreescribe completo cada sesión)

### Claude Code solo lee
- `ARCHITECTURE.md`
- `DECISIONS.md`
- `ROADMAP.md`

---

## Rutina de inicio de sesión (Claude Code)

1. Leer `STATUS.md` — ¿qué quedó pendiente?
2. Leer `DECISIONS.md` — ¿qué decisiones condicionan el trabajo de hoy?
3. Leer el archivo específico del área si es necesario (`ARCHITECTURE.md`, etc.)

---

## Rutina de cierre de sesión (Perplexity + usuario)

1. Actualizar `SESSIONS.md` con resumen
2. Actualizar `ROADMAP.md` con tareas completadas
3. Registrar nuevas decisiones en `DECISIONS.md` si las hay
4. Claude Code actualiza `STATUS.md` con lo que dejó pendiente

---

## Principio de auditoría

Antes de escribir cualquier archivo:
1. Leer el archivo actual
2. Detectar inconsistencias o info desactualizada
3. Corregir antes de agregar
