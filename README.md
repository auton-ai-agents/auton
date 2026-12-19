# Auton
Autons: Autonomous AI Agents for People and Organisations

 Auton

**Secure, governed AI bots for organisations — self-hosted, transparent and built for EU requirements.**

Auton is part of the [IntelStack](https://auton.b.intelstack.org) platform. Each member of an organisation can create personal AI bots ("Autons") that chat, use tools, browse the web, work with files and data, and run scheduled tasks. The platform provides multiple controls on what actually happened, when work runs and where data and credentials may go.

## Try Auton

🔗 **[auton.b.intelstack.org](https://auton.b.intelstack.org)**
> **Platform Code**
> The Auton platform's source code is currently available only to organisations registered for evaluation. Express your interest at: [IntelStack](https://intelstack.org/contact)

> **Access is currently limited to staff of public-sector organisations.**
> To request access:
> 1. [Register an account](https://auton.b.intelstack.org/register).
> 2. Submit the [contact form](https://auton.b.intelstack.org/contact) with your name, your organisation and your role.
>
> We review each request and confirm by email once your account is approved.

## Why Auton

| Focus | What it means |
|---|---|
| **Security** | Credentials the model can use but never read, an isolated and egress-filtered browser, and server-side checks before anything leaves the platform. |
| **Governance** | Organisations, roles and administrator policies decide which capabilities each member may use, with usage limits and single sign-on. |
| **Transparency** | Owners see bot's settings, saved access, history and actions. Actions return server receipts, when possible, instead of model claims. |
| **EU compliance** | Self-hosted on infrastructure you choose (IntelStack has been tested on OVHcloud and Scaleway in Europe), with human approval for changes and deletion that removes a person's data. |

## Features

### Autons and chat
- Personal Autons with a name, role, instructions and one of ten faces.
- Saved conversations, paginated history, deletion of single messages and saved "frequent" messages.
- File and image attachments; links in replies open in a new window.
- Personality per face and platform-wide guidelines set by the administrator.

### Tools
- **Planning** with visible progress.
- **Files** — list, read, write and delete in each Auton's own file space, with download receipts.
- **Memory** — save, search and forget, under the owner's control.
- **Reminders and schedules.**
- **Web** — search, static public-page reading, and a live, sandboxed Chromium browser the user can take over.
- **Media** — create images and videos, describe images, transcribe audio and speak replies.
- **Vault** — use stored sign-ins without revealing them.
- **Data** — read databases, export CSV/JSON and propose changes for approval.
- **Apps** — build small web apps (forms, pages, sign-up) from a declarative description; no generated code runs on the server.
- **Compute** — submit jobs to Linux instances and live desktops.
- **MCP** — call external MCP servers.

### Deterministic scheduling
Routines and reminders are rules on the server clock (cron, one-time, interval, daily, weekly, monthly or daily window), run by a separate worker — never decided by the model. Autons keep working while nobody is signed in.

### Vault
- Website sign-ins bound to the exact host; passwords bound to an exact filename.
- Values are never shown to the model or the user, and are encrypted together with their bot, owner and destination.
- A password is released only after the server confirms the page the browser is really showing.
- Every use and refusal is recorded; edit forms are pre-filled with the password hidden.

### Data connections
- PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, SQLite and SeaweedFS (S3).
- TLS verified or off, per connection, and a **Test** button with clear error messages.
- Reads follow the owner's permission; every change is staged and confirmed with the owner's password.

### Compute
- **Linux compute instances** — register your own machine or create a managed VM on OVHcloud, AWS, Scaleway, Azure or Google Cloud, with administrator quotas.
- **Live Linux desktop** in the browser.
- **Windows PC worker** — a small worker that runs jobs on a member's own PC.

### Voice
Local Voice Mode with speech-to-text and text-to-speech running on the server, voices per face and per-member permissions.

### MCP (Model Context Protocol)
MCP client and server, with policies for all members or per member.

### XMOD — Alter Ego check
An independent AI endpoint from a **different model family** reviews a reply, the conversation and what it produced. It has no tools and cannot change anything. Administrators register multiple AI endpoints, each tagged with capabilities (text, vision, image, video, speech, search, XMOD), and enable XMOD for everyone or per member.

### Platform Auton
A shared assistant for all members that answers from an administrator-managed document library, with notices and repeating reminders from the administrator.

### Quality and responsible use
- Opt-in self-improvement from user feedback, reviewed by administrators.
- Difficulty signals by category only — no message text is stored.
- Optional extra safeguards: model instructions to refuse unlawful or unethical use, and a content filter.

### Platform Admin
- Members, roles, registration (open, approval or closed) and per-member permissions.
- AI endpoints with capability tags and built-in conversation, image and video tests.
- Browser policy, Auton limits, file space and monthly AI usage limits.
- Policies for compute instances, Windows PC workers, MCP, Voice Mode, self-improvement, XMOD, data connections and apps.
- Platform email (SMTP). Features that are switched off disappear from members' screens.

### Accounts and security
- Email and password sign-in or single sign-on (OIDC, e.g. Keycloak); password reset by email.
- CSRF protection, rate-limited sign-in, re-authentication for sensitive actions and strict security headers.
- Multi-tenant isolation; logs record failure categories, never message content or keys.
- Installable as a web app on phones and desktops.

## Learn more

- [Autons compared with other open-source bot platforms]([auton_framework_comparison.html](https://intelstack.org/page/autons-autonomous-ai-agents-for-people-and-organisations-3))

---

Auton is designed to support GDPR and EU AI Act obligations; compliance depends on how each organisation configures and operates its deployment.
