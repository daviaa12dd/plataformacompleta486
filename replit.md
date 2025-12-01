# ExecutiveAI Pro - Replit Configuration

## Overview
ExecutiveAI Pro is a full-stack Business Management SaaS Platform designed to centralize and automate key business operations. It offers an integrated suite of tools including an executive dashboard, advanced workspace features, and critical third-party integrations to streamline management and communication. Key capabilities include real-time metrics, WhatsApp Business integration, biometric authentication, Google Calendar synchronization, banking integration, PWA support with push notifications, and a professional Canva-style label designer with thermal printer support. The platform is built with a multi-tenant architecture, ensuring secure and efficient operation for multiple organizations. Its business vision is to provide a comprehensive, automated solution for modern businesses, enhancing efficiency and market competitiveness.

## Recent Changes (December 1, 2025)
### Fresh GitHub Import to Replit - COMPLETED ✅
- **Project Import**: Successfully cloned from GitHub repository
- **Dependencies**: All npm packages installed (155 packages)
- **Database Setup**: PostgreSQL database configured and schema synchronized via `npm run db:push`
- **Database Initialization**: 9 default WhatsApp labels automatically created during startup
- **Environment Variables**: 
  - JWT_SECRET: Generated and configured as shared secret
  - SESSION_SECRET: Already configured by Replit
  - DATABASE_URL: Auto-configured by Replit PostgreSQL
- **Workflow Configuration**: 
  - Development server running `npm run dev` on port 5000
  - Vite + Express integrated server successfully started
  - Webview output configured for browser preview
- **Vite Configuration**: ✅ Already properly configured for Replit proxy
  - Host: 0.0.0.0
  - Port: 5000
  - allowedHosts: ['all'] for iframe proxy support
- **Deployment Configuration**: 
  - Type: VM (persistent server)
  - Build: `npm run build`
  - Run: `npm start`
- **.gitignore**: Created comprehensive .gitignore excluding node_modules, dist, logs, env files
- **Application Status**: ✅ FULLY OPERATIONAL
  - Server responding on port 5000
  - Vite development server initialized
  - Background job queues running
  - Database seeded and ready
  - All core systems active
- **Import Complete**: All setup steps completed and verified - ready for user access

### WhatsApp Labels System - CONFIGURED ✅
- **Etiquetas Padrão**: 9 etiquetas automáticas configuradas no banco
  - Contato inicial (Cinza) - formStatus: not_sent
  - Formulário incompleto (Amarelo) - formStatus: incomplete
  - Aprovado formulário (Verde) - formStatus: completed + qualificationStatus: approved
  - Reprovado formulário (Vermelho) - formStatus: completed + qualificationStatus: rejected
  - CPF aprovado (Rosa) - formStatus: cpf_approved
  - CPF reprovado (Ciano) - formStatus: cpf_rejected
  - Marcação de reunião pendente (Laranja) - formStatus: meeting_pending
  - Marcação de reunião completo (Azul) - formStatus: meeting_completed
  - Consultor (Roxo) - formStatus: consultor
- **Sincronização Automática**:
  - `leadSync.ts`: Sincroniza form_submissions → leads (via telefone)
  - `cpfCompliancePoller.ts`: Sincroniza datacorp_checks → leads (via CPF)
- **Logs Silenciados**: Aviso de "Supabase Owner não configurado" removido

## User Preferences
Language preference: Portuguese (Brazilian) for UI messages and console logs

## Replit Setup Instructions

### Required Steps (Already Completed)
1. ✅ Node.js modules installed via `npm install`
2. ✅ PostgreSQL database provisioned via Replit Database panel
3. ✅ Database schema synchronized via `npm run db:push`
4. ✅ JWT_SECRET environment variable configured
5. ✅ Workflow configured to run `npm run dev` on port 5000
6. ✅ Deployment configured for VM mode with production build

### Login Credentials (Default)
- **Email**: admin@example.com
- **Password**: To be generated on first startup (check server logs)
- Alternative from README: daviemericko@gmail.com / 123456

### Optional Configuration
The following integrations can be configured via the `/configuracoes` page or Replit Secrets:
- **Supabase**: For workspace synchronization and forms
- **Redis**: For improved caching performance (recommended Upstash)
- **Pluggy**: For banking integration
- **Evolution API**: For WhatsApp Business
- **Google Calendar API**: For calendar synchronization
- **Sentry**: For error monitoring
- **Resend**: For email services

## System Architecture
The application features a full-stack architecture with a clear separation between frontend and backend, built for multi-tenancy and high isolation.

### UI/UX Decisions
-   **Frontend Frameworks:** React 18 with TypeScript and Vite.
-   **Styling:** Tailwind CSS, Radix UI, and Shadcn/ui for a modern, responsive, and professional user interface.
-   **User Experience:** Supports PWA installation, push notifications, and biometric authentication. UI adapts for mobile and desktop.
-   **Label Designer:** A Canva-style interface using Fabric.js for creating labels with text, images, barcodes, and QR codes. Supports multiple label sizes, templates, PDF generation, and universal browser-based printing (works with any printer without external software).

### Technical Implementations
-   **Backend Framework:** Express.js with TypeScript.
-   **Database:** Supabase PostgreSQL, managed with Drizzle ORM.
-   **Authentication:** JWT and session-based, designed for multi-tenant isolation.
-   **Multi-Tenant Isolation:** Complete data and configuration separation between tenants with explicit `tenantId` filtering.
-   **Form System:** Multi-page wizard for public forms with page-level validation, progress tracking, and customizable pages.
-   **CPF Compliance Consultant System:** Utilizes a dual Supabase setup for workspace data and a global, multi-tenant CPF compliance cache. Features intelligent cache reuse for BigDataCorp API, LGPD-compliant encryption, and automatic cost tracking. Includes PDF download functionality for individual and bulk compliance reports, with secure tenant isolation.
-   **CPF Compliance → WhatsApp Label Sync:** Automatic polling system that monitors CPF compliance status changes (approved/rejected) in Supabase Master and updates WhatsApp lead labels accordingly. Runs every 3 minutes via `cpfCompliancePoller.ts`, similar to the form submission sync pattern. Labels include "CPF aprovado" (Rosa) and "CPF reprovado" (Ciano/Turquesa).
-   **Core Features:** Includes robust authentication, database connectivity, background job queues, rate limiting, and file upload support.
-   **Printing System:** 100% browser-based printing for any printer (thermal, inkjet, laser) via PDFKit + bwip-js for server-side PDF generation with embedded barcodes/QR codes, triggering the browser's print dialog. No external software required.

### System Design Choices
-   **Deployment Environment:** Node.js 20 on Replit.
-   **Development Workflow:** `npm run dev` for development, `npm run build` for production, `npm start` to run the production server.
-   **Database Management:** Drizzle ORM for schema synchronization (`npm run db:push`).
-   **State Management & Routing:** React Query (TanStack) for data fetching, React Router DOM for primary routes, and Wouter for sub-application routing.
-   **Configuration Storage:** Supabase credentials can be stored in the database, a local file (`data/supabase-config.json`), or environment variables, with a defined priority for retrieval.

## External Dependencies
The project integrates with several key third-party services and APIs:

-   **Supabase Cliente:** For synchronizing and storing form data, workspace pages, and boards.
-   **Supabase Master:** A dedicated instance for multi-tenant CPF compliance cache.
-   **BigDataCorp API:** For Brazilian CPF compliance and judicial process queries.
-   **Evolution API:** For WhatsApp Business integration.
-   **Google Calendar API:** For synchronizing calendar events.
-   **Pluggy Banking:** Integrates with over 200 Brazilian banks.
-   **Redis (e.g., Upstash):** Recommended for caching.
-   **Sentry:** For error monitoring and reporting.
-   **Resend:** For email delivery services.