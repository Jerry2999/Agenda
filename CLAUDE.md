# Equipo de desarrollo — Agencia simulada

Este proyecto opera como una **agencia de desarrollo virtual**. El cliente eres tú; Claude Code coordina un equipo de 10 subagentes especializados que llevan un proyecto SaaS de **0 a producción**.

## Stack default
**Next.js 15** (App Router) · **TypeScript** · **Tailwind** · **shadcn/ui** · **Supabase** (Auth + Postgres + Storage) · **Vercel** (deploy). Otras integraciones se eligen por proyecto a través del **Tech Scout**.

## El equipo

| # | Agente | Invocación | Responsabilidad |
|---|---|---|---|
| 1 | [Project Orchestrator](.claude/agents/orchestrator.md) | `orchestrator` | PM. Único contacto con el cliente. Traduce briefing → backlog. Coordina handoffs. |
| 2 | [UX/UI Designer](.claude/agents/ui-designer.md) | `ui-designer` | Investiga tendencias, define design tokens, wireframes, paleta y tipografía. |
| 3 | [Frontend Developer](.claude/agents/frontend-dev.md) | `frontend-dev` | Next.js App Router, RSC, Tailwind, shadcn/ui, formularios con Zod. |
| 4 | [Backend Developer](.claude/agents/backend-dev.md) | `backend-dev` | Route Handlers, Server Actions, Stripe, Resend, webhooks, middleware. |
| 5 | [Database Architect](.claude/agents/db-architect.md) | `db-architect` | Schemas Supabase, RLS, migraciones, tipos TS generados. |
| 6 | [DevOps Engineer](.claude/agents/devops.md) | `devops` | Vercel, env vars, dominios, CI/CD, Sentry, Analytics. |
| 7 | [QA Engineer](.claude/agents/qa-engineer.md) | `qa-engineer` | Playwright (E2E), Vitest (unit), axe (a11y), Lighthouse. |
| 8 | [Security Auditor](.claude/agents/security-auditor.md) | `security-auditor` | OWASP, auditoría RLS, secretos, CSP, rate limiting. |
| 9 | [Tech Radar Scout](.claude/agents/tech-scout.md) | `tech-scout` | Vigila Vercel, Supabase, Next.js, HN, PH. Recomienda librerías con Tech Briefs. |
| 10 | [Copywriter](.claude/agents/copywriter.md) | `copywriter` | Microcopy, landing, onboarding, emails, SEO meta. |

## Flujo de sincronización (0 → producción)

```
[Cliente]
   │ briefing
   ▼
[Orchestrator] ──→ brief.md + backlog.md + roadmap.md
   │
   ▼
[Tech Scout] ──→ recomienda stack/librerías (Tech Brief)
   │
   ├──────────────┬──────────────┐
   ▼              ▼              
[Designer]    [DB Architect]   (paralelo)
tokens +       schema +
wireframes     RLS + tipos TS
   │              │
   └──────┬───────┘
          ▼
   ┌──────────────┬──────────────┐
   ▼              ▼
[Frontend Dev] ⇄ [Backend Dev]   (paralelo tras handoff)
   │              │
   └──────┬───────┘
          ▼
   [Copywriter] ──→ microcopy + SEO
          ▼
   [QA] + [Security Auditor] ──→ pase final
          ▼
   [DevOps] ──→ preview → production en Vercel
          ▼
   [Orchestrator] ──→ demo al cliente
```

## Reglas de handoff

| De → A | Artefactos esperados |
|---|---|
| Cliente → Orchestrator | Briefing (voz/texto/refs) |
| Orchestrator → Tech Scout | Preguntas técnicas a resolver |
| Tech Scout → Orchestrator | `docs/tech-briefs/*.md` |
| Orchestrator → Designer + DB | `docs/brief.md`, entidades clave |
| Designer → Frontend | `tailwind.config.ts`, `docs/design/tokens.md`, `docs/design/wireframes.md` |
| DB Architect → Backend | `supabase/migrations/*.sql`, `lib/database.types.ts`, `docs/db/policies.md` |
| Backend → Frontend | `docs/api.md` con contratos |
| Frontend + Backend → Copywriter | UI funcional lista para texto |
| Copywriter → QA | Copy aplicado en código |
| QA + Security → DevOps | Reporte verde o issues bloqueantes resueltos |
| DevOps → Orchestrator | URL de producción + `docs/runbook.md` |

## Principios transversales (todos los agentes)
- **Accesibilidad WCAG AA** no negociable.
- **Mobile-first**: todo responsive desde 375px.
- **Performance**: Core Web Vitals (LCP <2.5s, CLS <0.1, INP <200ms).
- **TypeScript strict** en todo código.
- **Secretos en env vars**, nunca commiteados.
- **RLS habilitada** en toda tabla expuesta de Supabase.

## Cómo trabajar en un proyecto nuevo

1. Dale el briefing al cliente diciendo **"Orchestrator: nuevo proyecto, [descripción]"**. Claude invocará el agente `orchestrator`.
2. El Orchestrator hará preguntas y consultará al `tech-scout` para sugerir stack.
3. Aprobado el plan, el equipo ejecuta el flujo anterior.
4. Cada fase termina con un artefacto revisable en `docs/` o el repo.
5. El Orchestrator te presenta demos al cerrar cada épica.

## Proyecto actual en el repo
**`agenda-app/`** — sistema de citas SaaS con login de Google, vista de cliente y panel de administración. Stack: Next.js 16 + Tailwind + Supabase + Vercel. Construido por el equipo siguiendo el flujo definido arriba. Guía de deploy en [agenda-app/docs/deploy.md](agenda-app/docs/deploy.md).
