# DECISIONS — Garendil

> Decisiones técnicas y estratégicas vigentes.
> Perplexity y el usuario escriben este archivo. Claude Code solo lo lee.

## Formato
Cada decisión tiene ID, fecha, estado y contexto.
Estado: VIGENTE | SUPERSEDED | EN_REVISIÓN

---

## DEC-001 — Nombre del producto
- **Fecha**: 2026-04-09
- **Estado**: VIGENTE
- **Decisión**: El producto se llama **Garendil** (nombre anterior: Integritas — descartado).
- **Repos**: todos bajo la org `github.com/garendil`

---

## DEC-002 — Stack técnico base
- **Fecha**: 2026-05-29
- **Estado**: VIGENTE
- **Decisión**:
  - Backend: Python + FastAPI (`garendil-api`)
  - Frontend: Next.js 14 + TypeScript + Tailwind (`garendil-web`)
  - Workers/ETL: Python + Scrapy/requests (`garendil-workers`)
  - Infra: Docker-compose + nginx (`garendil-infra`)
  - DB: PostgreSQL
  - Pagos/donativos: Culqi

---

## DEC-003 — Modelo de scoring IER
- **Fecha**: 2026-05-29
- **Estado**: VIGENTE
- **Decisión**: Índice de Exposición al Riesgo (IER) con 3 dimensiones:
  1. Corrupción (contratos irregulares, sanciones, procesos judiciales)
  2. Competencia (trayectoria vs. cargo)
  3. Adecuación al cargo (perfil vs. funciones)
- Modelo híbrido: reglas explícitas → Isolation Forest → ML supervisado (fase futura)

---

## DEC-004 — Fuentes de datos fase 1
- **Fecha**: 2026-05-29
- **Estado**: VIGENTE
- **Decisión**:
  - OSCE: API REST OCDS (prioridad 1)
  - MEF Portal Transparencia: scraping
  - Contraloría General: scraping + PDF parsing
  - Poder Judicial: scraping
  - INFOBRAS: scraping
  - RENIEC y SUNAT: NO viables en fase 1 (requieren convenio)

---

## DEC-005 — Sitio web público
- **Fecha**: 2026-05-29
- **Estado**: VIGENTE
- **Decisión**: El sitio es público, sin login, orientado a ciudadanos/periodistas/investigadores.
  - Prototipo HTML: `garendil.html` en repo `garendil/garendil`
  - Frontend definitivo: Next.js en `garendil/garendil-web`
  - Tono: cívico y moderno (ref: Poder Monitor México)
  - Paleta: dark mode por defecto, acento rojo cívico `#e63946` + teal `#2ec4b6`

---

## DEC-006 — Organización GitHub
- **Fecha**: 2026-05-29
- **Estado**: VIGENTE
- **Decisión**: Todos los repos viven bajo `github.com/garendil`.
  La cuenta personal `rodhandev` no es propietaria de ningún repo de Garendil.
