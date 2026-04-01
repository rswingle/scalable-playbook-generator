# System Architecture

## Overview

The Scaling Playbook Generator is a **Next.js static site** with **Supabase** as the backend. The architecture follows a **three-tier model**:

1. **Presentation Layer**: Next.js frontend with React components
2. **Business Logic Layer**: Playbook generation engines and form handlers
3. **Data Layer**: Supabase (PostgreSQL + Auth + Real-time)

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      User Interface                          │
│                   (Next.js App Router)                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Questionnaire│  │  Playbook    │  │    Export    │      │
│  │    Wizard    │  │   Viewer     │  │   Handlers   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                    Business Logic Layer                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Form       │  │  Playbook    │  │   Export     │      │
│  │  Handlers    │  │  Generator   │  │   Engines    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                       Data Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Supabase    │  │ PostgreSQL   │  │   Auth &     │      │
│  │   Client     │  │  Database    │  │    RLS       │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

## Layer Responsibilities

### Presentation Layer (Next.js)

**Responsibilities:**
- Render UI components
- Handle user interactions
- Manage form state
- Display generated playbooks
- Handle export triggers

**Key Technologies:**
- Next.js 16 App Router
- React 19 Server Components
- Tailwind CSS for styling
- shadcn/ui for component library
- React Hook Form for form management
- Zustand/Context for state management

**Routes Structure:**
```
/                          → Landing page
/questionnaire             → Multi-step questionnaire
/questionnaire/step/[step] → Individual steps
/playbook/[id]             → View generated playbook
/playbook/[id]/export      → Export handlers
/dashboard                 → User's saved playbooks (optional)
/api/*                     → API routes
```

### Business Logic Layer

**Responsibilities:**
- Validate form inputs
- Apply playbook generation rules
- Template composition
- Format data for exports
- Handle business logic separation

**Core Modules:**

#### 1. Form Handlers
```typescript
// lib/handlers/form-handler.ts
- validateStep(step, data)
- saveProgress(data)
- completeQuestionnaire(data)
- retrieveSavedProgress(id)
```

#### 2. Playbook Generator
```typescript
// lib/generators/playbook-generator.ts
- generateExecutiveSummary(inputs)
- generateOrgStructure(inputs)
- generateKPITracker(inputs)
- generateProcessChecklist(inputs)
- generateHiringRoadmap(inputs)
- composePlaybook(sections)
```

#### 3. Export Engines
```typescript
// lib/exporters/
- pdf-generator.ts     → PDF generation
- markdown-generator.ts → Markdown conversion
- notion-exporter.ts   → Notion API integration
```

### Data Layer (Supabase)

**Responsibilities:**
- Persistent storage
- Data integrity
- Authentication
- Row-level security
- Real-time updates (optional)

**Supabase Features Used:**
- **Database**: PostgreSQL for structured data
- **Auth**: User authentication (optional)
- **RLS**: Row-level security policies
- **Storage**: Store generated PDFs (optional)
- **Realtime**: Live updates (optional)

## Component Architecture

### Component Hierarchy

```
AppLayout
├── Navigation
├── QuestionnaireWizard
│   ├── StepIndicator
│   ├── BusinessStageStep
│   ├── CompanySizeStep
│   ├── IndustryStep
│   ├── RevenueStep (optional)
│   └── GrowthGoalsStep
├── PlaybookViewer
│   ├── ExecutiveSummary
│   ├── OrgStructure
│   ├── KPITracker
│   ├── ProcessChecklist
│   └── HiringRoadmap
└── ExportDialog
    ├── ExportOptions
    └── FormatSelector
```

### Component Patterns

#### 1. Container/Presenter Pattern
```typescript
// Container: Handles logic and data
components/questionnaire/QuestionnaireWizard.tsx

// Presenter: Renders UI
components/questionnaire/QuestionnaireWizardView.tsx
```

#### 2. Composition Pattern
```typescript
// Playbook composed of sections
components/playbook/PlaybookViewer.tsx
  ├── sections/ExecutiveSummary.tsx
  ├── sections/OrgStructure.tsx
  ├── sections/KPITracker.tsx
  └── sections/ProcessChecklist.tsx
```

#### 3. Custom Hook Pattern
```typescript
hooks/use-questionnaire.ts  → Form state logic
hooks/use-playbook.ts      → Playbook operations
hooks/use-export.ts         → Export functionality
```

## State Management Strategy

### Client State (Zustand/Context)

**Questionnaire State:**
```typescript
interface QuestionnaireState {
  currentStep: number
  responses: Partial<QuestionnaireResponse>
  isComplete: boolean
  savedId?: string
  actions: {
    nextStep()
    prevStep()
    updateResponse(field, value)
    saveProgress()
    submit()
  }
}
```

**Playbook State:**
```typescript
interface PlaybookState {
  playbook: Playbook | null
  isGenerating: boolean
  error?: Error
  actions: {
    generate(inputs)
    export(format)
    reset()
  }
}
```

### Server State (Supabase)

**Responses Table:**
- Stores questionnaire submissions
- Indexed by user_id (if auth enabled)
- Timestamped for versioning

**Playbooks Table:**
- Generated playbook content
- Linked to response_id
- Supports updates and regeneration

## Data Flow

### Questionnaire Flow

```
User Input
   │
   ▼
Form Validation (Zod schema)
   │
   ├─▶ Invalid → Show errors
   │
   └─▶ Valid → Update state
          │
          ▼
   Auto-save to localStorage (debounced)
          │
          ▼
   Save to Supabase (on step change)
          │
          ▼
   Complete → Generate playbook
```

### Generation Flow

```
Questionnaire Responses
   │
   ▼
Validate completeness
   │
   ├─▶ Incomplete → Redirect to missing step
   │
   └─▶ Complete → Extract inputs
          │
          ▼
   Rule Engine (template selection)
          │
          ├─▶ Business Stage rules
          ├─▶ Industry-specific rules
          └─▶ Company size rules
          │
          ▼
   Section Generation (parallel)
   │
   ├─▶ Executive Summary
   ├─▶ Org Structure
   ├─▶ KPI Tracker
   ├─▶ Process Checklist
   └─▶ Hiring Roadmap
   │
   ▼
   Compose Playbook
   │
   ▼
   Save to Supabase
   │
   ▼
   Return to Viewer
```

### Export Flow

```
Playbook Data
   │
   ▼
Select Export Format
   │
   ├─▶ PDF → Generate PDF → Download
   ├─▶ Markdown → Convert .md → Download
   └─▶ Notion → Format blocks → Push to API
```

## Security Architecture

### Authentication (Optional)

**Flow:**
1. User signs in via Supabase Auth
2. JWT issued and stored in HTTP-only cookie
3. Middleware validates JWT on protected routes
4. RLS policies enforce data access

**RLS Policies:**
```sql
-- Users can only see their own responses
CREATE POLICY "Users can view own responses"
ON responses FOR SELECT
USING (auth.uid() = user_id);

-- Users can only insert their own data
CREATE POLICY "Users can insert own responses"
ON responses FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

### API Security

**Rate Limiting:**
- Next.js rate limiting middleware
- Per-IP limits on API endpoints

**Input Validation:**
- Zod schemas on all inputs
- SQL injection prevention (Supabase parameterized queries)
- XSS prevention (React escaping)

## Performance Optimization

### Static Generation

**Strategy:**
- Pre-render common pages at build time
- Use ISR for dynamic content
- Cache Supabase queries with React Query

**Implementation:**
```typescript
// Generate static pages for common playbooks
export async function generateStaticParams() {
  const templates = await getCommonTemplates()
  return templates.map(t => ({ id: t.id }))
}
```

### Client-Side Optimization

**Code Splitting:**
- Dynamic imports for export handlers
- Route-based splitting (automatic in Next.js)

**Image Optimization:**
- Next.js Image component
- Lazy loading for heavy components

**Debouncing:**
- Auto-save with 500ms debounce
- Search/filter inputs debounced

## Deployment Architecture

### Static Site Deployment

**Vercel (Recommended):**
```
Next.js Build → Static Export → CDN Edge
```

**Alternative: Netlify**
```
Next.js Build → Static HTML → Netlify Edge
```

### Backend Deployment

**Supabase Cloud:**
- Managed PostgreSQL
- Built-in authentication
- Automatic scaling

**Database Migrations:**
```bash
supabase db push
```

## Extensibility Points

### Adding New Questionnaire Steps

1. Define step in `types/questionnaire.ts`
2. Create step component in `components/questionnaire/steps/`
3. Add route in `app/questionnaire/step/[step]/`
4. Update wizard navigation

### Adding New Playbook Sections

1. Define section type in `types/playbook.ts`
2. Create generator function in `lib/generators/sections/`
3. Add section to `PlaybookViewer`
4. Update export handlers to include section

### Adding New Export Formats

1. Create exporter in `lib/exporters/[format]-exporter.ts`
2. Implement `generate(data)` function
3. Add option to `ExportDialog`
4. Register in export handlers

### Customizing Templates

**Templates Table:**
```sql
CREATE TABLE templates (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  category TEXT,
  content JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Usage:**
- Admin users can create/edit templates
- Templates stored as JSON in database
- Generator fetches and applies templates

## Monitoring & Observability

### Client-Side

**Error Tracking:**
- Sentry for error monitoring
- Log to Supabase `error_logs` table

**Analytics:**
- Vercel Analytics for page views
- Custom events for playbook generation

### Server-Side

**Database Monitoring:**
- Supabase dashboard for query performance
- Slow query log

**API Performance:**
- Response time tracking
- Error rate monitoring

## Technology Rationale

### Why Next.js?

- Static site generation for fast loads
- Server components for performance
- API routes for backend logic
- Excellent DX with TypeScript
- Vercel deployment integration

### Why Supabase?

- PostgreSQL with managed hosting
- Built-in authentication
- Real-time capabilities (optional)
- Row-level security
- Easy local development

### Why This Architecture?

**Separation of Concerns:**
- UI, logic, and data layers isolated
- Easy to test and maintain
- Clear boundaries between modules

**Scalability:**
- Static frontend scales horizontally
- Supabase handles database scaling
- Can add caching layer if needed

**Maintainability:**
- Modular component structure
- Type-safe with TypeScript
- Clear data flow
- Extensible without major refactoring

## Future Considerations

### Potential Enhancements

1. **AI-Augmented Generation**
   - Integrate OpenAI/Anthropic API
   - Generate custom content based on inputs
   - Cache results to reduce API calls

2. **Collaboration Features**
   - Share playbooks with team
   - Comments and feedback
   - Version history

3. **Analytics Dashboard**
   - Track playbook usage
   - Measure completion rates
   - User feedback collection

4. **Advanced Exports**
   - Google Docs integration
   - PowerPoint presentation
   - Excel workbooks with formulas

### Migration Path

**If scale requires:**
- Move to Next.js API routes → Express/Fastify
- Add Redis caching layer
- Implement queue for heavy operations
- Consider dedicated file storage (S3)

---

**Next:** See [Database Schema](./database-schema.md) for data model details.
