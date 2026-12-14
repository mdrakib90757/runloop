# Runloop — Ops Console Frontend

Standalone Next.js (App Router) + React + TypeScript + Tailwind CSS v4 frontend for **Runloop** (transferred from `linear-workspace-app/fieldnote-app` and rebranded to `Runloop` / `Runloop AI`).

## Architecture & Key Files

- **Design System & Animations:** `src/app/globals.css`
  - Matte canvas (`#E6E8EC`), crisp white cards (`#FFFFFF`), lime-green accent (`#C8F64B`), card bottom shadows (`.fn-card-shadow`, `.fn-subcard-shadow`, `.fn-shell-shadow`), hover-reveal ultra-thin scrollbars, and micro-animations (`.fn-animate-in`, `.fn-modal-in`, `.fn-toast-in`, `.fn-float-slow`, `.fn-flow-dash`).
- **State Management:** `src/context/WorkspaceContext.tsx`
  - Multi-workspace switcher (`Ops workspace`, `Engineering sandbox`, `EU production`) with per-workspace folders, live counters, approvals, environment safety badges (`SANDBOX`, `EU-PROD`), and FastAPI bearer tokens (`rl_live_ops_...`, `rl_sandbox_eng_...`, `rl_live_eu_...`).
  - Enterprise SSO session state (`Okta SAML 2.0`, `Google Workspace`, `Microsoft Entra ID`, `WebAuthn Passkey`).
  - Global modals (`⌘K` Command Search, `+ New workflow`, `Share`) and live Toast notifications.
- **Seed Data & Types:** `src/types/fieldnote.ts`, `src/data/mockWorkspace.ts`
- **Layout Chrome:** `src/components/layout/AppShell.tsx`, `ActivityRail.tsx`, `WorkspaceSidebar.tsx`

## App Router Pages

| Route | Purpose |
|---|---|
| `/` | Default `Finance` folder dashboard |
| `/overview` | `Runs today` 24H dot-matrix telemetry, `Workflows` tabs, `Needs you` approval queue |
| `/folders/[folderId]` | Dynamic folder & subfolder dashboards |
| `/workflows` | Full workspace workflows directory |
| `/approvals` | Pending approvals queue (`Approve` / `Decline`) |
| `/runs` | Global run activity log |
| `/queued` | Queued runs console (`Pause queue`, `Retry all now`, 4 KPI cards, filterable table) |
| `/integrations` | Integrations hub (`Stripe`, `NetSuite`, `Slack`, `Okta`, `Rippling`, `Gusto`, `Ramp`, `DocuSign`, `Linear`) |
| `/ai` | `Runloop AI` conversational ops assistant |
| `/settings` | Account, Enterprise SSO & SCIM toggles, Passkeys, and FastAPI Bearer Tokens |
| `/login` | Enterprise SSO login screen with animated telemetry backdrop |

## Running Locally

```bash
cd D:\runloop
npm install
npm run dev
```

## Connecting Python FastAPI Backend (Next Steps)

1. Replace `INITIAL_FOLDERS` / `WORKSPACE_PRESETS` reads in `WorkspaceContext.tsx` with `fetch()` calls to your FastAPI endpoints (`/api/v1/workspaces/{id}/folders`, `/workflows`, `/queued`, `/approvals`, `/integrations`).
2. Pass the workspace token (`rl_live_...`) via `Authorization: Bearer <token>`.
3. Wire `/ai` (`src/app/ai/page.tsx`) to your FastAPI streaming LLM endpoint (`/api/v1/ai/chat`).
