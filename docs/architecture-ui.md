# OSC - UI Architecture

**Date:** 2026-07-10
**Part:** UI
**Path:** `ui/`

## Role in the System

The UI is the operator-facing board for the OSC control plane. It exposes the working surfaces for companies, agents, issues, goals, approvals, plugins, secrets, costs, profiles, runtime settings, workspaces, and catalog/starter flows.

In local development, the UI is served by the server using Vite dev middleware rather than as a separate standalone backend/frontend split.

## Entry and Build Model

- **Main entry:** `ui/src/main.tsx`
- **Dev server (standalone script):** `vite`
- **Bundled into local dev path via:** server Vite middleware
- **UI package name:** `@paperclipai/ui`

This means local operator flows are same-origin with the API, reducing cross-origin complexity during development.

## Primary Route Surface

The page layer under `ui/src/pages/` is broad and maps closely to server capabilities. Representative route/page clusters include:

- **Core overview:** `Dashboard.tsx`, `DashboardLive.tsx`, `Activity.tsx`, `Inbox.tsx`
- **Company/project/goal work:** `Companies.tsx`, `Projects.tsx`, `ProjectDetail.tsx`, `Goals.tsx`, `GoalDetail.tsx`
- **Issue and chat workflows:** `Issues.tsx`, `IssueDetail.tsx`, `BoardChat.tsx`, `MyIssues.tsx`
- **Agents/org:** `Agents.tsx`, `AgentDetail.tsx`, `Org.tsx`, `OrgChart.tsx`, `NewAgent.tsx`
- **Approvals/costs/workspaces:** `Approvals.tsx`, `Costs.tsx`, `Workspaces.tsx`, `ExecutionWorkspaceDetail.tsx`, `ProjectWorkspaceDetail.tsx`
- **Plugin/runtime admin:** `PluginManager.tsx`, `PluginPage.tsx`, `PluginSettings.tsx`, `CompanySettingsPluginPage.tsx`
- **Security/settings/secrets:** `Auth.tsx`, `InstanceSettings.tsx`, `InstanceGeneralSettings.tsx`, `InstanceExperimentalSettings.tsx`, `Secrets.tsx`, `ProfileSettings.tsx`
- **Starter/bootstrap UX:** `BoardClaim.tsx`, `BootstrapSetupUxLab.tsx`, `TeamCatalog.tsx`

The page inventory suggests the UI is not a minimal admin console; it is a full operational workspace for the orchestration system.

## Client Stack

Key client dependencies from `ui/package.json`:

- React 19
- Vite 6
- React Router 7
- TanStack React Query
- Tailwind CSS 4
- Lexical and MDXEditor
- Mermaid
- DnD Kit
- Lucide React

This stack supports:

- SPA navigation
- server-backed data fetching and mutation
- editor-rich and chat-rich interfaces
- diagram rendering and richer workspace interactions

## UI Architecture Pattern

The UI follows a page-oriented SPA pattern with shared support code under:

- `ui/src/components/`
- `ui/src/hooks/`
- `ui/src/lib/`
- `ui/src/plugins/`
- `ui/src/styles/`

Testing is colocated across many page files, indicating route-level behavior is part of the intended quality boundary.

## Data Flow

At a high level:

1. The server exposes REST-like route families under `/api`
2. The React app consumes those APIs from same origin
3. Query/mutation state is coordinated through TanStack Query
4. Plugin and chat-specific flows bridge back to server-controlled runtime features

Because the UI is served by the same process during dev, route and auth assumptions are tightly coupled to server behavior.

## UI-Specific Brownfield Notes

- A large number of `.test.tsx` files sit beside pages, so UI changes often have route-level test impact.
- The UI has explicit plugin and workspace runtime surfaces, not just generic settings pages.
- Several UX lab pages exist (`*UxLab*`, `DesignGuide.tsx`, `BootstrapSetupUxLab.tsx`), which suggests experimental or iterative design flows are part of active development.
- The route surface is wide enough that navigation, permissions, and query invalidation should be treated as first-class risks during changes.

## Extension Guidance

When changing the UI:

- start at the relevant page component in `ui/src/pages/`
- trace shared logic into `ui/src/lib/` and `ui/src/hooks/`
- verify matching API routes and auth assumptions in `server/src/routes/`
- treat plugin pages and workspace pages as cross-cutting features, not isolated screens

---

_Generated for BMAD brownfield context_
