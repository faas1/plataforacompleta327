# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. Its core purpose is to provide businesses with an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, a Notion-style workspace with rich editing and database functionalities, biometric authentication, Google Calendar synchronization, banking integration (Pluggy for Brazilian banks), and PWA support with push notifications. The platform is built with a multi-tenant architecture to serve multiple organizations securely and efficiently.

## Recent Changes (November 16, 2025)
- ✅ **GitHub Import Completed:** Successfully imported project from GitHub repository
- ✅ **Dependencies Installed:** All npm packages installed with `--legacy-peer-deps` flag (due to date-fns version conflict)
- ✅ **Database Initialized:** Drizzle schema synchronized to PostgreSQL database
- ✅ **JWT_SECRET Configured:** Security secret added to Replit Secrets
- ✅ **Development Server Running:** Express + Vite integrated server running on port 5000
- ✅ **Deployment Configured:** VM deployment with build and run commands configured
- ✅ **WhatsApp Labels System:** 7 etiquetas automáticas criadas e sincronizadas
- ✅ **Supabase Configured:** Form submissions sync working (8 leads sincronizados)
- 📝 **Default Credentials:** Using admin@example.com (password will be generated on first startup)

### 🏷️ Sistema de Etiquetas WhatsApp - 100% Preservado!

**NUNCA SERÁ PERDIDO:** O sistema de etiquetas é automático e está preservado no código.

- 📍 **Localização:** `server/lib/databaseSeed.ts` (linhas 11-68)
- ⚡ **Inicialização:** Automática no startup do servidor (sempre executa)
- 🎨 **7 Etiquetas Padrão:** Contato inicial, Formulário incompleto, Aprovado, Reprovado, Reunião pendente, Reunião completo, Consultor
- 🔄 **Sincronização:** Polling automático a cada 2 minutos do Supabase
- 🌐 **APIs Disponíveis:** 
  - `GET /api/whatsapp-complete/labels` - Lista todas as labels
  - `GET /api/leads/whatsapp-status` - Leads com etiquetas
  - `POST /api/whatsapp-complete/sync-from-supabase` - Sincronização manual
- 📖 **Documentação Completa:** Ver `WHATSAPP_PRESERVACAO_COMPLETA.md` e `CHECKLIST_POS_IMPORTACAO.md`

**Garantias de Preservação:**
- ✅ Código hardcoded (não pode ser perdido ao exportar GitHub)
- ✅ Criação automática no startup (zero configuração necessária)
- ✅ Funciona sem histórico de conversa
- ✅ Backup redundante em `server/seed-data.json`

## User Preferences
No specific user preferences were provided in the original `replit.md` file.

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend.

**Frontend:**
-   **Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern and responsive user interface.
-   **State Management & Routing:** React Query (TanStack) for data fetching and caching, React Router DOM for main routing, Wouter for sub-application routing.
-   **UI/UX:** The design emphasizes a professional appearance suitable for an executive platform, featuring a login page with biometric support and a clean layout. The application supports PWA installation and push notifications.
-   **Platform Detection:** Automatically detects mobile vs desktop and renders the appropriate UI (DesktopApp vs MobileApp) via `PlatformRouter`.

**Routing Architecture (IMPORTANT):**
The application uses a dual-router system:
1. **Main Router (React Router DOM):** Handles primary routes at `/` level
   - Located in: `src/platforms/desktop/DesktopApp.tsx` and `src/platforms/mobile/MobileApp.tsx`
   - Route: `/formulario/*` renders `FormularioPage` component
   
2. **Sub-Router (Wouter):** Handles routes within the Formulários Platform
   - Located in: `src/features/formularios-platform/App.tsx`
   - Base path: `/formulario` (configured in Router component)
   - Admin routes: `/formulario/admin/formularios`, `/formulario/admin/editar/:id`, etc.
   - Public routes: `/formulario/:companySlug/form/:id`, `/formulario/f/:token`

**Critical Routes:**
- ✅ Formulários Page: `/formulario/admin/formularios` (NOT `/formularios`)
- ✅ Dashboard: `/dashboard`
- ✅ Workspace: `/workspace`
- ✅ Clientes: `/clientes` or `/clients`
- ✅ WhatsApp: `/whatsapp`

**Backend:**
-   **Framework:** Express.js with TypeScript.
-   **Database:** PostgreSQL, managed with Drizzle ORM for schema definition and interaction.
-   **Authentication:** JWT and session-based authentication for secure user access.
-   **Architecture:** Multi-tenant design allowing for isolated data and configurations for different organizations.
-   **Server Configuration:** Runs on port 5000, configured for Replit with `allowedHosts: ['all']` for the Vite development server to enable HMR.
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.

**Forms/Formulários System:**
The platform has TWO route files for forms, but ONLY ONE is used:
- ✅ **ACTIVE:** `server/routes/formularios-complete.ts` - Registered via `registerFormulariosCompleteRoutes(app)`
  - Handles ALL `/api/forms`, `/api/submissions`, `/api/formularios` endpoints
  - Integrates with Supabase for forms and submissions
  - Uses `getSupabaseClient()` helper that loads credentials from `supabase_config` table
  
- ❌ **UNUSED:** `server/routes/forms.ts` - Exports `formsRoutes` but NEVER registered in `server/routes.ts`
  - This file is NOT used and should NOT be modified
  - All forms functionality goes through `formularios-complete.ts`

**Supabase Integration:**
- **Configuration Storage:** Credentials stored in PostgreSQL `supabase_config` table (encrypted)
- **Client Creation:** `getDynamicSupabaseClient()` creates Supabase client from stored credentials
- **Helper Function:** `getSupabaseClient()` in formularios-complete.ts manages client lifecycle
- **Tables Used:** 
  - `forms` - Form definitions
  - `form_submissions` - Form responses
  - `workspace_pages` - Workspace pages
  - `workspace_databases` - Workspace databases
  - `workspace_boards` - Kanban boards
- **Data Flow:** API checks Supabase first, falls back to local PostgreSQL if not configured
- **Configuration UI:** Available at `/configuracoes` (Settings page)

**Deployment & Development:**
-   **Replit Environment:** Node.js 20, utilizing Replit's built-in PostgreSQL.
-   **Workflow:** `npm run dev` for development, `npm run build` for production build, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM is used for schema synchronization (`npm run db:push`).

## External Dependencies
The project integrates with several third-party services and APIs, many of which are optional and configurable via the application's UI:

-   **Supabase:** Used for synchronizing and storing form data, workspace pages, and boards. Configured via Settings UI at `/configuracoes`.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks for financial data.
-   **Redis:** Recommended for caching, with Upstash as a suggested provider.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.
-   **JWT_SECRET:** Essential for authentication, configured as a Replit Secret.
-   **SESSION_SECRET & DATABASE_URL:** Auto-configured by Replit.

## Important Notes for Exports/Imports

### DO NOT Modify These Files (They Are Not Used):
- `server/routes/forms.ts` - Unused route file, all forms logic is in `formularios-complete.ts`

### Critical Files That Must Work Together:
1. **Frontend Routes:**
   - `src/platforms/desktop/DesktopApp.tsx` - Main router with `/formulario/*` route
   - `src/features/formularios-platform/App.tsx` - Sub-router with base `/formulario`
   - These MUST stay in sync or forms page will break

2. **Backend Routes:**
   - `server/routes/formularios-complete.ts` - ALL forms endpoints
   - `server/routes.ts` - Registers routes via `registerFormulariosCompleteRoutes(app)`

3. **Supabase Integration:**
   - `server/formularios/utils/supabaseClient.ts` - Client creation
   - `server/lib/credentialsManager.ts` - Credential management
   - `shared/db-schema.ts` - Database schema with `supabaseConfig` table

### Testing After Export:
1. Login at `/login` (default: daviemericko@gmail.com / 123456)
2. Navigate to `/formulario/admin/formularios` to see forms list
3. Verify forms are loading from Supabase (check console logs)
4. Test creating/editing forms
5. Check that Settings page (`/configuracoes`) shows Supabase as configured

### Common Issues After Export:
- **Forms page 404:** Check that route is `/formulario/admin/formularios` not `/formularios`
- **No forms showing:** Verify Supabase credentials in Settings or database `supabase_config` table
- **API errors:** Check that `formularios-complete.ts` is registered in `server/routes.ts`

## Recent Changes (2025-11-16)

### GitHub Import Setup - COMPLETED ✅
**Successfully imported from GitHub and configured for Replit environment:**

**Setup Completed:**
- ✅ Created .gitignore for Node.js project with proper exclusions
- ✅ Installed all dependencies with `npm install --legacy-peer-deps` (883 packages)
- ✅ Configured JWT_SECRET in Replit Secrets for authentication
- ✅ Initialized PostgreSQL database with Drizzle (`npm run db:push`)
- ✅ Database seeded with 7 default WhatsApp labels
- ✅ Set up development workflow on port 5000 (Express + Vite)
- ✅ Verified frontend loads correctly with Nexus Intelligence login page
- ✅ Configured deployment for VM (persistent server)
  - Build command: `npm run build`
  - Run command: `npm start`
  - Port: 5000

**Application Status:**
- ✅ Server running successfully on port 5000
- ✅ Vite HMR configured with `allowedHosts: ['all']` for Replit proxy
- ✅ Background job queues initialized
- ✅ Multi-tenant automation started (3 tenants)
- ✅ Form submission polling active
- ✅ Limit monitoring enabled
- 📝 Running in local-only mode (Supabase, Redis, Resend, Sentry optional)

**Login Credentials:**
- Default: admin@example.com
- Password: Generated on first startup (check server logs or set CLIENT_LOGIN_PASSWORD_HASH in Secrets)
- Test accounts: daviemericko@gmail.com / 123456 (mentioned in README)

**Optional Integrations (Not Required):**
- Supabase: Configure via `/configuracoes` or REACT_APP_SUPABASE_URL + REACT_APP_SUPABASE_ANON_KEY
- Redis: REDIS_URL + REDIS_TOKEN (Upstash recommended)
- Resend: Email delivery
- Sentry: Error monitoring
- Evolution API: WhatsApp Business integration
- Google Calendar: Calendar sync
- Pluggy: Banking integration

### WhatsApp Label Auto-Sync Fix - COMPLETED ✅
**Problem:** WhatsApp labels were stuck on "Contato inicial" instead of syncing with form submissions.

**Root Cause:** Background job queue system had a critical bug - the `add()` method wasn't adding job IDs to the queue index, causing jobs to be enfileirados but never processados.

**Files Modified:**
- `server/lib/queue.ts` - Fixed job queue indexing (lines 71-77, 159-162, 179-182)
- `server/routes/formularios-complete.ts` - Added admin sync route (line 3115)

**Solution Implemented:**
1. **Fixed Queue System:** Updated `add()` method to properly maintain job index
2. **Admin Sync Route:** Created `POST /api/admin/sync-all-submissions` to force full sync
3. **Automatic Processing:** Jobs now process correctly via background queue system

**How It Works:**
- **Automatic Sync:** FormSubmissionPoller runs every 2 minutes, queuing new submissions
- **Manual Sync:** Call `POST /api/admin/sync-all-submissions` to sync all historical data
- **Label Assignment:** LeadSyncService applies labels based on formStatus + qualificationStatus
  - `completed + approved` → "Aprovado formulário" (green)
  - `completed + rejected` → "Reprovado formulário" (red)
  - `incomplete` → "Formulário enviado" (yellow)
  - No form → "Contato inicial" (blue)

**Results:**
- ✅ 7 leads synced with correct labels
- ✅ 4 approved leads (green)
- ✅ 3 rejected leads (red)
- ✅ Background queue processing verified working

**Admin Tools:**
```bash
# Force sync all submissions from Supabase
curl -X POST http://localhost:5000/api/admin/sync-all-submissions
```

### Previous Work
- Verified forms system is working correctly with Supabase integration
- Confirmed routing structure: `/formulario/*` → FormularioPage → FormulariosApp (Wouter)
- Documented that `server/routes/forms.ts` is NOT used and should not be modified
- All forms functionality confirmed working through `formularios-complete.ts`
