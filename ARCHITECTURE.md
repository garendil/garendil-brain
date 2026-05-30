# ARCHITECTURE — Garendil

> Documento de arquitectura técnica. Perplexity lo actualiza con el usuario.
> Claude Code solo lee este archivo, no lo modifica.

---

## Repos y responsabilidades

| Repo | Propósito | Stack |
|------|-----------|-------|
| `garendil/garendil` | Prototipo HTML, repo raíz | HTML |
| `garendil/garendil-api` | Backend: motor IER, endpoints REST | Python + FastAPI |
| `garendil/garendil-web` | Frontend público | Next.js 14 + TypeScript + Tailwind |
| `garendil/garendil-workers` | Scrapers y ETL | Python + Scrapy |
| `garendil/garendil-infra` | Infraestructura | Docker-compose + nginx |
| `garendil/garendil-brain` | Documentación y decisiones | Markdown |

---

## Flujo de datos

```
Fuentes públicas (OSCE API, MEF scraping, Contraloría, PJ)
        ↓
garendil-workers (ETL + normalización)
        ↓
PostgreSQL (datos normalizados)
        ↓
garendil-api (motor IER + endpoints REST)
        ↓
garendil-web (Next.js — SSR para SEO)
```

---

## Motor IER

- **Input**: datos de un funcionario (contratos, sanciones, trayectoria)
- **Output**: score 0–100 por dimensión + score agregado IER
- **Dimensiones**: Corrupción (peso 0.5) · Competencia (peso 0.25) · Adecuación (peso 0.25)
- **Versión actual**: v0.7 — reglas explícitas + Isolation Forest
- **Versión futura**: ML supervisado con feedback de usuarios expertos

---

## Infraestructura objetivo

| Componente | Fase 1 | Fase 2+ |
|------------|--------|---------|
| API hosting | Render (free tier) | Hetzner VPS |
| DB | PostgreSQL gestionado (Supabase) | Hetzner PostgreSQL |
| Workers | Cron jobs (GitHub Actions) | Cron en Hetzner |
| CDN | — | Cloudflare |
| Frontend | Vercel | Vercel |

---

## Decisiones de arquitectura

Ver `DECISIONS.md` para el registro completo de decisiones con fecha, estado y contexto.
