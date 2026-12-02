# Project Desk — Executive & Technical Release Notes (v1.0.0 – v1.3.4)

Online Page: https://widiru83.github.io/project-desk-/release-notes.html

---

## v1.3.4 — Unified Multi-Platform AI, Stakeholder Matrix & Enterprise RBAC
**Executive Summary:** Unifies all Project Desk editions—**Web PWA**, **Chrome Extension**, **Desktop App (Windows, macOS, Linux)**, and **Server Enterprise**—with flexible opt-in AI (Built-in PMO Engine, Local Ollama/vLLM, and BYOK External API), cross-backend Stakeholder management with Power-Interest Matrix, refined Web UI/UX, and Enterprise RBAC governance.

### Web PWA & Chrome Extension
- **Opt-In Flexible AI (`+ Add AI / API`):** Default remains the zero-network *Built-in PMO Engine*; users can optionally connect External APIs (OpenAI-compatible, Gemini, Claude) or Localhost Ollama with strict local API key isolation (never exported in backups).
- **Focused Landing & Restore Experience:** Dedicated Restore Backup modal (Local `.json`/`.pdesk` & Google Drive), *Open Existing Project* shortcut for returning users, and automatic multi-edition adoption tracking.
- **UI/UX & Accessibility Polish:** Upgraded `WorkspaceHome`, `CompactWebHeader`, `WebWorkspaceNavigation`, `WebReportCenter`, matte *Soft Paper* theme, and 122 passing Playwright + Axe-core checks.
- **Chrome Extension v1.3.4:** Inline Jira API Token & Bounded JQL technical guide (`updated >= -90d ORDER BY updated DESC`), optional host permissions for AI endpoints, and Google Drive OAuth support.

### Desktop (3 OS) & Server Enterprise
- **Desktop (Windows, macOS, Linux):** Node.js IPC proxy for Local Ollama & External APIs (zero browser CORS), distributed as clean portable `.zip` archives with per-OS installation guides.
- **Server Enterprise Edition:** Centralized PostgreSQL persistence with real-time SSE sync, JWT authentication, and granular custom RBAC (`ADMIN`, `MEMBER`, `VIEWER`, `canManageBudget`, `allowedMenus`, `readOnly`).
- **Enterprise AI Gateway:** Server-side External AI Gateway and on-premise Ollama/vLLM integration where credentials stay strictly on the server and financial context respects RBAC privileges.
- **Cross-Backend Stakeholders Module:** Full Stakeholder Register, Engagement Plan, Communication Plan, and Power-Interest Matrix linked to WBS, Risks, Change Requests, Documents, and Objectives.

---

## v1.3.0 – v1.3.3 — Web PWA Ecosystem, Chrome Extension & Multi-POV Workspace
**Executive Summary:** Expanded Project Desk from desktop-only into browser-native **Web PWA** and **Chrome Extension** editions with offline IndexedDB + Web Workers, Google Drive Auto-Backup, Jira Cloud Auto-Sync, and adaptive POV workspaces (*PMO*, *Agile/Scrum*, *Product*, *Operations*).

- **Web Workers & Offline Storage:** Background workers for imports, planning, and Excel/CSV/ZIP report exports.
- **Google Drive Auto-Backup & Jira Sync:** Cloud backup/restore and direct Atlassian REST API v3 sync in Chrome Extension.
- **Offline Voice-to-MoM & Spotlight Search (`⌘K`):** Local Whisper transcription and bilingual offline user manual.

---

## v1.2.0 – v1.2.4 — On-Device AI Copilot, Cost Engine & Service Desk SLA
**Executive Summary:** Delivered deterministic On-Device PMO Copilot, Effort-Weighted S-Curve EVM (`PV`, `EV`, `AC`, `CPI`, `SPI`), Cost & Commitment Engine (`EAC`), 7-state Kanban, Multi-Timezone SLA Engine, and Asset/License Expiry tracking.

---

## v1.1.0 — Critical Path Method, Risk Register & Change Control
**Executive Summary:** Introduced deterministic CPM scheduling (topological sort, forward/backward pass, float, cycle detection), inclusive working-day calendars, Risk Register (1–25 + EMV), Change Request CCB workflow, and RFC-4180 CSV export sanitization.

---

## v1.0.0 — Offline-First Personal PMO Foundation
**Executive Summary:** Initial desktop release establishing local-first data sovereignty with native SQLite persistence, PBKDF2 local authentication, Portfolio Overview, and hierarchical WBS (`1.1.1`) with anti-double-counting leaf roll-ups.
