# Database Schema

## Overview

The database schema uses **Supabase (PostgreSQL)** with a focus on data integrity, security, and scalability. The design separates concerns between questionnaire responses, generated playbooks, and optional user authentication.

## Entity Relationship Diagram

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│   profiles   │    ┌───▶│  responses   │    ┌───▶│  playbooks   │
│              │    │    │              │    │    │              │
│ - id         │    │    │ - id         │    │    │ - id         │
│ - email      │    │    │ - profile_id │    │    │ - response_id│
│ - name       │    │    │ - stage      │    │    │ - content    │
│ - created_at │    │    │ - company_size│    │    │ - format     │
│              │    │    │ - industry   │    │    │ - created_at │
└──────────────┘    │    │ - revenue    │    │    │              │
                   │    │ - goals      │    │    └──────────────┘
                   │    │ - created_at │    │
                   │    │              │    │
                   │    └──────────────┘    │
                   │                          │
                   │    ┌──────────────┐     │
                   └───▶│  templates   │◀────┘
                        │              │
                        │ - id         │
                        │ - name       │
                        │ - category   │
                        │ - content    │
                        │ - created_at │
                        └──────────────┘
```

## Tables

### 1. `profiles`

Stores user profile information (optional - used if authentication is enabled).

```sql
CREATE TABLE profiles (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  preferences JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_profiles_email ON profiles(email);
CREATE INDEX idx_profiles_created_at ON profiles(created_at DESC);
```

**Columns:**
- `id` (UUID): Primary key, matches Supabase Auth user ID
- `email` (TEXT): User's email address
- `full_name` (TEXT): Display name
- `avatar_url` (TEXT): Profile picture URL
- `preferences` (JSONB): User settings (theme, default export format, etc.)
- `created_at` (TIMESTAMPTZ): Account creation timestamp
- `updated_at` (TIMESTAMPTZ): Last update timestamp

**Preferences Schema:**
```typescript
interface Preferences {
  theme: 'light' | 'dark' | 'system'
  defaultExportFormat: 'pdf' | 'markdown' | 'notion'
  autoSave: boolean
  notifications: boolean
}
```

---

### 2. `responses`

Stores questionnaire submissions.

```sql
CREATE TABLE responses (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  profile_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  stage TEXT NOT NULL CHECK (stage IN ('startup', 'growth', 'scale')),
  company_size TEXT NOT NULL CHECK (company_size IN ('1-10', '11-50', '51-200', '200+')),
  industry TEXT NOT NULL,
  revenue_range TEXT CHECK (revenue_range IN ('<100k', '100k-500k', '500k-1m', '1m-5m', '5m-10m', '10m+')),
  growth_goals TEXT[] NOT NULL,
  metadata JSONB DEFAULT '{}',
  is_complete BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_responses_profile_id ON responses(profile_id);
CREATE INDEX idx_responses_created_at ON responses(created_at DESC);
CREATE INDEX idx_responses_stage ON responses(stage);
CREATE INDEX idx_responses_industry ON responses(industry);
CREATE INDEX idx_responses_is_complete ON responses(is_complete);

-- Full-text search on industry
CREATE INDEX idx_responses_industry_fts ON responses USING gin(to_tsvector('english', industry));
```

**Columns:**
- `id` (UUID): Unique response identifier
- `profile_id` (UUID): Foreign key to profiles (nullable for anonymous users)
- `stage` (TEXT): Business stage (startup, growth, scale)
- `company_size` (TEXT): Number of employees
- `industry` (TEXT): Industry sector
- `revenue_range` (TEXT): Annual revenue (optional)
- `growth_goals` (TEXT[]): Array of selected growth goals
- `metadata` (JSONB): Additional questionnaire data
- `is_complete` (BOOLEAN): Whether questionnaire is completed
- `created_at` (TIMESTAMPTZ): Submission timestamp
- `updated_at` (TIMESTAMPTZ): Last update timestamp

**Metadata Schema:**
```typescript
interface ResponseMetadata {
  source: 'web' | 'api' | 'import'
  referrer?: string
  userAgent?: string
  completionTime?: number // seconds
  skippedSteps?: string[]
}
```

**Growth Goals Options:**
```typescript
type GrowthGoal =
  | 'increase-revenue'
  | 'expand-team'
  | 'enter-new-markets'
  | 'launch-products'
  | 'improve-efficiency'
  | 'raise-capital'
  | 'acquire-customers'
  | 'build-partnerships'
```

---

### 3. `playbooks`

Stores generated playbook content.

```sql
CREATE TABLE playbooks (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  response_id UUID NOT NULL REFERENCES responses(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  content JSONB NOT NULL,
  format TEXT DEFAULT 'structured' CHECK (format IN ('structured', 'markdown', 'custom')),
  template_version TEXT DEFAULT '1.0',
  is_published BOOLEAN DEFAULT false,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_playbooks_response_id ON playbooks(response_id);
CREATE INDEX idx_playbooks_created_at ON playbooks(created_at DESC);
CREATE INDEX idx_playbooks_is_published ON playbooks(is_published);

-- GIN index for JSONB content queries
CREATE INDEX idx_playbooks_content ON playbooks USING gin(content);
```

**Columns:**
- `id` (UUID): Unique playbook identifier
- `response_id` (UUID): Foreign key to responses (cascade delete)
- `title` (TEXT): Generated playbook title
- `content` (JSONB): Structured playbook content
- `format` (TEXT): Content format type
- `template_version` (TEXT): Version of template used
- `is_published` (BOOLEAN): Public/private visibility
- `created_at` (TIMESTAMPTZ): Generation timestamp
- `updated_at` (TIMESTAMPTZ): Last update timestamp

**Content Schema:**
```typescript
interface PlaybookContent {
  executiveSummary: {
    overview: string
    keyChallenges: string[]
    priorities: string[]
  }
  orgStructure: {
    currentTeam: Role[]
    recommendedTeam: Role[]
    gaps: string[]
  }
  kpiTracker: {
    metrics: KPIMetric[]
    targets: Record<string, number>
    reporting: string
  }
  processChecklist: {
    phase: string
    tasks: ChecklistTask[]
  }[]
  hiringRoadmap: {
    quarter: string
    roles: HiringRole[]
    budget: number
  }[]
  customSections?: Record<string, any>
}

interface Role {
  title: string
  count: number
  priority: 'critical' | 'important' | 'nice-to-have'
}

interface KPIMetric {
  name: string
  category: 'revenue' | 'growth' | 'efficiency' | 'team'
  current?: number
  target: number
  unit: string
}

interface ChecklistTask {
  id: string
  task: string
  owner: string
  status: 'todo' | 'in-progress' | 'done'
  dependencies?: string[]
}

interface HiringRole {
  title: string
  count: number
  timeline: string
  priority: 'critical' | 'important' | 'nice-to-have'
  budget?: number
}
```

---

### 4. `templates`

Stores customizable playbook templates (admin/user-created).

```sql
CREATE TABLE templates (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  profile_id UUID REFERENCES profiles(id) ON DELETE SET NULL,
  name TEXT NOT NULL,
  description TEXT,
  category TEXT CHECK (category IN ('industry', 'stage', 'custom')),
  content JSONB NOT NULL,
  is_public BOOLEAN DEFAULT false,
  is_active BOOLEAN DEFAULT true,
  version TEXT DEFAULT '1.0',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_templates_profile_id ON templates(profile_id);
CREATE INDEX idx_templates_category ON templates(category);
CREATE INDEX idx_templates_is_public ON templates(is_public);
CREATE INDEX idx_templates_is_active ON templates(is_active);
```

**Columns:**
- `id` (UUID): Unique template identifier
- `profile_id` (UUID): Creator (null for system templates)
- `name` (TEXT): Template display name
- `description` (TEXT): Template description
- `category` (TEXT): Template type
- `content` (JSONB): Template structure
- `is_public` (BOOLEAN): Shared with all users
- `is_active` (BOOLEAN): Enabled/disabled
- `version` (TEXT): Template version
- `created_at` (TIMESTAMPTZ): Creation timestamp
- `updated_at` (TIMESTAMPTZ): Last update timestamp

**Content Schema:**
```typescript
interface TemplateContent {
  sections: TemplateSection[]
  variables: TemplateVariable[]
  rules: TemplateRule[]
}

interface TemplateSection {
  id: string
  type: 'executive-summary' | 'org-structure' | 'kpi' | 'checklist' | 'hiring' | 'custom'
  title: string
  template: string // Handlebars template
  condition?: string // Conditional inclusion
}

interface TemplateVariable {
  name: string
  type: 'text' | 'number' | 'array' | 'object'
  source: 'response' | 'computed'
  required: boolean
}

interface TemplateRule {
  condition: string // Applied when this is true
  actions: string[] // Template modifications
}
```

---

## Row-Level Security (RLS)

### Enable RLS

```sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE responses ENABLE ROW LEVEL SECURITY;
ALTER TABLE playbooks ENABLE ROW LEVEL SECURITY;
ALTER TABLE templates ENABLE ROW LEVEL SECURITY;
```

### Policies

#### Profiles

```sql
-- Users can view their own profile
CREATE POLICY "Users can view own profile"
ON profiles FOR SELECT
USING (auth.uid() = id);

-- Users can update their own profile
CREATE POLICY "Users can update own profile"
ON profiles FOR UPDATE
USING (auth.uid() = id);

-- Users can insert their own profile (via trigger)
CREATE POLICY "Users can insert own profile"
ON profiles FOR INSERT
WITH CHECK (auth.uid() = id);
```

#### Responses

```sql
-- Users can view their own responses
CREATE POLICY "Users can view own responses"
ON responses FOR SELECT
USING (auth.uid() = profile_id);

-- Users can insert responses linked to their profile
CREATE POLICY "Users can insert own responses"
ON responses FOR INSERT
WITH CHECK (auth.uid() = profile_id);

-- Users can update their own responses
CREATE POLICY "Users can update own responses"
ON responses FOR UPDATE
USING (auth.uid() = profile_id);

-- Users can delete their own responses
CREATE POLICY "Users can delete own responses"
ON responses FOR DELETE
USING (auth.uid() = profile_id);
```

#### Playbooks

```sql
-- Users can view playbooks from their responses
CREATE POLICY "Users can view own playbooks"
ON playbooks FOR SELECT
USING (
  EXISTS (
    SELECT 1 FROM responses
    WHERE responses.id = playbooks.response_id
    AND responses.profile_id = auth.uid()
  )
);

-- Users can insert playbooks from their responses
CREATE POLICY "Users can insert own playbooks"
ON playbooks FOR INSERT
WITH CHECK (
  EXISTS (
    SELECT 1 FROM responses
    WHERE responses.id = playbooks.response_id
    AND responses.profile_id = auth.uid()
  )
);

-- Users can update their own playbooks
CREATE POLICY "Users can update own playbooks"
ON playbooks FOR UPDATE
USING (
  EXISTS (
    SELECT 1 FROM responses
    WHERE responses.id = playbooks.response_id
    AND responses.profile_id = auth.uid()
  )
);
```

#### Templates

```sql
-- Everyone can view active public templates
CREATE POLICY "Public templates are viewable by everyone"
ON templates FOR SELECT
USING (is_public = true AND is_active = true);

-- Users can view their own templates (including private)
CREATE POLICY "Users can view own templates"
ON templates FOR SELECT
USING (auth.uid() = profile_id);

-- Users can insert their own templates
CREATE POLICY "Users can insert own templates"
ON templates FOR INSERT
WITH CHECK (auth.uid() = profile_id);

-- Users can update their own templates
CREATE POLICY "Users can update own templates"
ON templates FOR UPDATE
USING (auth.uid() = profile_id);

-- Users can delete their own templates
CREATE POLICY "Users can delete own templates"
ON templates FOR DELETE
USING (auth.uid() = profile_id);
```

---

## Triggers & Functions

### Update Timestamp Trigger

```sql
-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to all tables
CREATE TRIGGER update_profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_responses_updated_at
  BEFORE UPDATE ON responses
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_playbooks_updated_at
  BEFORE UPDATE ON playbooks
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_templates_updated_at
  BEFORE UPDATE ON templates
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
```

### Auto-Create Profile on Auth

```sql
-- Function to create profile on signup
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (id, email, full_name)
  VALUES (
    NEW.id,
    NEW.email,
    COALESCE(NEW.raw_user_meta_data->>'full_name', '')
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Trigger to call function on signup
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION public.handle_new_user();
```

---

## Data Validation

### Check Constraints

Already included in table definitions:

- `responses.stage`: Must be 'startup', 'growth', or 'scale'
- `responses.company_size`: Must match employee ranges
- `responses.revenue_range`: Must match revenue brackets
- `playbooks.format`: Must be valid format type
- `templates.category`: Must be valid category

### Additional Validation (Application Layer)

```typescript
// Zod schemas for validation
import { z } from 'zod'

export const ResponseSchema = z.object({
  id: z.string().uuid(),
  profile_id: z.string().uuid().nullable(),
  stage: z.enum(['startup', 'growth', 'scale']),
  company_size: z.enum(['1-10', '11-50', '51-200', '200+']),
  industry: z.string().min(1),
  revenue_range: z.enum(['<100k', '100k-500k', '500k-1m', '1m-5m', '5m-10m', '10m+']).optional(),
  growth_goals: z.array(z.enum([
    'increase-revenue',
    'expand-team',
    'enter-new-markets',
    'launch-products',
    'improve-efficiency',
    'raise-capital',
    'acquire-customers',
    'build-partnerships'
  ])).min(1),
  metadata: z.object({
    source: z.enum(['web', 'api', 'import']),
    referrer: z.string().optional(),
    userAgent: z.string().optional(),
    completionTime: z.number().optional(),
    skippedSteps: z.array(z.string()).optional()
  }),
  is_complete: z.boolean(),
  created_at: z.string().datetime(),
  updated_at: z.string().datetime()
})
```

---

## Migration Strategy

### Initial Setup

```bash
# Create migration file
supabase migration new initial_schema

# Run migration
supabase db push
```

### Version Control

```bash
# Generate migration
supabase migration new add_playbook_version_field

# Apply to local
supabase db reset

# Push to remote
supabase db push
```

### Seeding Initial Data

```sql
-- Seed system templates
INSERT INTO templates (id, profile_id, name, description, category, content, is_public, is_active, version)
VALUES
  (
    gen_random_uuid(),
    NULL,
    'Tech Startup Template',
    'Playbook template for technology startups',
    'industry',
    '{
      "sections": [...],
      "variables": [...],
      "rules": [...]
    }'::jsonb,
    true,
    true,
    '1.0'
  ),
  (
    gen_random_uuid(),
    NULL,
    'Scale-Up Template',
    'Playbook for scaling businesses',
    'stage',
    '{
      "sections": [...],
      "variables": [...],
      "rules": [...]
    }'::jsonb,
    true,
    true,
    '1.0'
  );
```

---

## Backup & Recovery

### Backup Strategy

- **Daily automated backups** (Supabase managed)
- **Point-in-time recovery** (7-day retention)
- **Export schema** to version control

### Export Schema

```bash
# Export schema to SQL file
pg_dump -h <db-host> -U <db-user> -d <db-name> --schema-only > schema.sql

# Export data
pg_dump -h <db-host> -U <db-user> -d <db-name> --data-only > data.sql
```

---

## Performance Considerations

### Indexing Strategy

- **Foreign keys**: Indexed for JOIN performance
- **Query patterns**: Indexes on frequently filtered columns
- **Full-text search**: GIN indexes on text fields
- **JSONB queries**: GIN indexes for content searches

### Query Optimization

```typescript
// Bad: N+1 query problem
const responses = await supabase
  .from('responses')
  .select('*')

for (const response of responses) {
  const playbook = await supabase
    .from('playbooks')
    .select('*')
    .eq('response_id', response.id)
}

// Good: Single query with JOIN
const data = await supabase
  .from('responses')
  .select(`
    *,
    playbooks (*)
  `)
```

### Caching Strategy

- **Response cache**: Cache generated playbooks for 24h
- **Template cache**: Cache templates in memory
- **Query results**: Use Supabase query caching

---

**Next:** See [API Design](./api-design.md) for API endpoints and contracts.
