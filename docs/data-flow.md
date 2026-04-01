# Data Flow

## Overview

This document describes how data flows through the Scaling Playbook Generator system, from user input through playbook generation to export.

## High-Level Data Flow

```
┌─────────────┐
│   User      │
│   Input     │
└──────┬──────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              Questionnaire Wizard (Frontend)            │
│  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐   │
│  │ Step 1 │→▶│ Step 2 │→▶│ Step 3 │→▶│ Step 4 │   │
│  └────────┘  └────────┘  └────────┘  └────────┘   │
│       │                                            │
│       ▼                                            │
│  ┌────────────────┐                                │
│  │  Form State    │◀──── Validate (Zod)            │
│  └────────────────┘                                │
└──────┬───────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              State Persistence Layer                    │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │ localStorage │  │ Supabase     │                   │
│  │  (debounced) │  │ (on step)    │                   │
│  └──────────────┘  └──────────────┘                   │
└──────┬───────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              Questionnaire Complete                     │
└──────┬───────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              Playbook Generation Engine                   │
│  ┌──────────────┐                                       │
│  │  Input       │                                       │
│  │  Validation │                                       │
│  └──────┬───────┘                                       │
│         │                                               │
│         ▼                                               │
│  ┌──────────────────────────┐                           │
│  │  Template Selection      │                           │
│  │  (Rule-based / AI)       │                           │
│  └──────┬───────────────────┘                           │
│         │                                               │
│         ▼                                               │
│  ┌────────────────────────────┐                         │
│  │  Section Generation        │                         │
│  │  ├─ Executive Summary     │                         │
│  │  ├─ Org Structure         │                         │
│  │  ├─ KPI Tracker           │                         │
│  │  ├─ Process Checklist      │                         │
│  │  └─ Hiring Roadmap        │                         │
│  └──────┬─────────────────────┘                         │
│         │                                               │
│         ▼                                               │
│  ┌──────────────┐                                       │
│  │  Compose     │                                       │
│  │  Playbook    │                                       │
│  └──────┬───────┘                                       │
└────────┼───────────────────────────────────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────┐
│              Database Layer (Supabase)                   │
│  ┌──────────────┐  ┌──────────────┐                   │
│  │  responses   │  │  playbooks   │                   │
│  └──────────────┘  └──────────────┘                   │
└──────┬───────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              Playbook Viewer (Frontend)                  │
│  ┌────────────────────────────────────────┐             │
│  │  Render Sections                      │             │
│  │  ├─ Executive Summary View           │             │
│  │  ├─ Org Structure View               │             │
│  │  ├─ KPI Tracker View                 │             │
│  │  ├─ Process Checklist View            │             │
│  │  └─ Hiring Roadmap View              │             │
│  └────────────────────────────────────────┘             │
└──────┬───────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────┐
│              Export Handlers                            │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  PDF Export  │  │  MD Export   │  │ Notion Exp. │ │
│  └──────┬───────┘  └──────┬───────┘  └──────┬─────┘ │
└─────────┼──────────────────┼──────────────────┼─────────┘
          │                  │                  │
          ▼                  ▼                  ▼
    ┌─────────┐       ┌─────────┐       ┌─────────┐
    │ PDF File │       │ MD File  │       │ Notion   │
    └─────────┘       └─────────┘       └─────────┘
```

## Detailed Data Flow

### 1. Questionnaire Input Flow

```
User Action              Component               Action
─────────────────────────────────────────────────────────────
Select option       →  FormStep            →  Update form state
                     │                        │
                     ▼                        ▼
                  Zod validation           Debounced save
                     │                        │
                     ├─ Valid → State         ├─ 500ms delay
                     │          update        │
                     └─ Invalid → Show       └─ localStorage
                                errors          │
                                                 ▼
                                          Save to Supabase
                                          (on step change)
```

**Sequence Diagram:**

```
User    →   FormStep    →    FormState    →    localStorage
 │             │                │                 │
 │  Select     │  Update        │  Debounce
 │  Option     │  State         │  Save
 │             │                │                 │
 └─────────────┴────────────────┴─────────────────│
                                                │
                                                ▼
                                         Supabase Client
                                         (background save)
```

---

### 2. Form State Persistence

```
┌─────────────────────────────────────────────────────────────┐
│                     Form State                                │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  State: {                                           │  │
│  │    currentStep: 2,                                  │  │
│  │    responses: {                                     │  │
│  │      stage: 'growth',                                │  │
│  │      company_size: '11-50',                         │  │
│  │      industry: 'Technology',                         │  │
│  │      growth_goals: ['expand-team']                  │  │
│  │    },                                                │  │
│  │    savedId: 'response-uuid'                          │  │
│  │  }                                                    │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
│  Persistence Strategy:                                     │
│  1. localStorage - Immediate (on every change)             │
│  2. Supabase - On step change (debounced 500ms)           │
│  3. Session storage - Temporary (if needed)               │
└─────────────────────────────────────────────────────────────┘
```

**Implementation:**

```typescript
// hooks/use-questionnaire.ts
const updateResponse = (field: string, value: any) => {
  // 1. Update local state
  setState(prev => ({
    ...prev,
    responses: { ...prev.responses, [field]: value }
  }))

  // 2. Save to localStorage (immediate)
  localStorage.setItem('questionnaire', JSON.stringify({
    ...state.responses,
    [field]: value
  }))

  // 3. Save to Supabase (debounced)
  debouncedSave()
}

const debouncedSave = debounce(async () => {
  await supabase
    .from('responses')
    .upsert({
      id: state.savedId,
      profile_id: session?.user?.id,
      ...state.responses,
      updated_at: new Date().toISOString()
    })
}, 500)
```

---

### 3. Questionnaire Submission Flow

```
User clicks "Generate"
       │
       ▼
Validate all fields
       │
       ├─ Missing → Show error, redirect to step
       │
       └─ Complete → Create response record
                        │
                        ▼
                  Generate playbook
                        │
                        ▼
                  Save playbook
                        │
                        ▼
                  Redirect to viewer
```

**Detailed Flow:**

```
1. Form Validation
   ┌─────────────────────────────────────────────┐
   │  Validate all required fields               │
   │  - stage: required                         │
   │  - company_size: required                  │
   │  - industry: required                      │
   │  - growth_goals: required, min 1            │
   │  - revenue_range: optional                 │
   └─────────────────────────────────────────────┘
                    │
                    ▼
2. Create Response Record
   ┌─────────────────────────────────────────────┐
   │  INSERT INTO responses                     │
   │  SET is_complete = true                    │
   │  RETURN response_id                         │
   └─────────────────────────────────────────────┘
                    │
                    ▼
3. Generate Playbook
   ┌─────────────────────────────────────────────┐
   │  Call playbook generator                    │
   │  ├─ Select template (rule-based)           │
   │  ├─ Generate sections                      │
   │  └─ Compose final playbook                │
   └─────────────────────────────────────────────┘
                    │
                    ▼
4. Save Playbook
   ┌─────────────────────────────────────────────┐
   │  INSERT INTO playbooks                     │
   │  SET response_id = response_id              │
   │  SET content = generated_content            │
   │  RETURN playbook_id                         │
   └─────────────────────────────────────────────┘
                    │
                    ▼
5. Redirect
   ┌─────────────────────────────────────────────┐
   │  Redirect to /playbook/[playbook_id]        │
   └─────────────────────────────────────────────┘
```

---

### 4. Playbook Generation Flow

```
Response Data
      │
      ▼
┌─────────────────────────────────────────────────────────────┐
│              Playbook Generator                              │
│                                                               │
│  1. Input Processing                                          │
│     ┌─────────────────────────────────────────────────┐      │
│     │  Extract and validate inputs                     │      │
│     │  { stage, company_size, industry, goals }      │      │
│     └─────────────────────────────────────────────────┘      │
│                        │                                    │
│                        ▼                                    │
│  2. Template Selection                                        │
│     ┌─────────────────────────────────────────────────┐      │
│     │  if (industry === 'Technology') {              │      │
│     │    template = 'tech-startup'                   │      │
│     │  }                                               │      │
│     │  else if (stage === 'scale') {                  │      │
│     │    template = 'scale-up'                       │      │
│     │  }                                               │      │
│     └─────────────────────────────────────────────────┘      │
│                        │                                    │
│                        ▼                                    │
│  3. Section Generation (Parallel)                            │
│     ┌─────────────┐  ┌─────────────┐  ┌────────────┐     │
│     │ Executive   │  │ Org         │  │ KPI         │     │
│     │ Summary     │  │ Structure   │  │ Tracker     │     │
│     │             │  │             │  │             │     │
│     └─────────────┘  └─────────────┘  └────────────┘     │
│     ┌─────────────┐  ┌─────────────┐                      │
│     │ Process     │  │ Hiring      │                      │
│     │ Checklist   │  │ Roadmap     │                      │
│     │             │  │             │                      │
│     └─────────────┘  └─────────────┘                      │
│                        │                                    │
│                        ▼                                    │
│  4. Composition                                               │
│     ┌─────────────────────────────────────────────────┐      │
│     │  playbook = {                                   │      │
│     │    executiveSummary,                            │      │
│     │    orgStructure,                                │      │
│     │    kpiTracker,                                  │      │
│     │    processChecklist,                            │      │
│     │    hiringRoadmap                                │      │
│     │  }                                              │      │
│     └─────────────────────────────────────────────────┘      │
│                                                               │
└───────────────────────────────────────────────────────────────┘
      │
      ▼
Generated Playbook
```

**Section Generation Example:**

```typescript
// lib/generators/sections/executive-summary.ts
export async function generateExecutiveSummary(
  inputs: QuestionnaireResponse
): Promise<ExecutiveSummary> {
  const challenges = determineChallenges(inputs)
  const priorities = determinePriorities(inputs)

  return {
    overview: generateOverview(inputs),
    keyChallenges: challenges,
    priorities: priorities
  }
}

function determineChallenges(inputs: QuestionnaireResponse): string[] {
  const challenges = []

  // Rule-based logic
  if (inputs.stage === 'startup') {
    challenges.push('Finding product-market fit')
    challenges.push('Limited resources')
  }

  if (inputs.company_size === '1-10') {
    challenges.push('Building initial team')
    challenges.push('Establishing processes')
  }

  if (inputs.industry === 'Technology') {
    challenges.push('Competitive landscape')
    challenges.push('Talent acquisition')
  }

  return challenges
}

function determinePriorities(inputs: QuestionnaireResponse): string[] {
  const priorities: string[] = []

  // Map growth goals to priorities
  if (inputs.growth_goals.includes('increase-revenue')) {
    priorities.push('Focus on revenue-generating activities')
  }

  if (inputs.growth_goals.includes('expand-team')) {
    priorities.push('Build hiring pipeline')
  }

  return priorities
}
```

---

### 5. Export Flow

```
Playbook Content
      │
      ▼
User selects export format
      │
      ├────────────────┬────────────────┬────────────────┐
      │                │                │                │
      ▼                ▼                ▼                ▼
┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
│   PDF     │   │  Markdown │   │  Notion   │   │   Custom  │
│  Exporter │   │  Exporter │   │  Exporter │   │  Exporter │
└─────┬─────┘   └─────┬─────┘   └─────┬─────┘   └─────┬─────┘
      │               │               │               │
      ▼               ▼               ▼               ▼
┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐
│ Generate│   │ Convert │   │  Format │   │  Apply  │
│   PDF   │   │   to MD  │   │ blocks  │   │ template│
└─────┬───┘   └─────┬───┘   └─────┬───┘   └─────┬───┘
      │              │              │              │
      ▼              ▼              ▼              ▼
  PDF File        MD File      Notion URL     Custom File
      │              │              │              │
      ▼              ▼              ▼              ▼
  Download       Download     Open/Save     Download
```

**PDF Export Implementation:**

```typescript
// lib/exporters/pdf-exporter.ts
import { Document, Page, Text, View } from '@react-pdf/renderer'

export async function generatePDF(playbook: Playbook): Promise<Blob> {
  const blob = await pdf(
    <Document>
      <Page size="A4">
        <View style={styles.section}>
          <Text style={styles.title}>{playbook.title}</Text>
          <Text style={styles.heading}>Executive Summary</Text>
          <Text>{playbook.content.executiveSummary.overview}</Text>
        </View>
      </Page>
    </Document>
  ).toBlob()

  return blob
}
```

**Markdown Export Implementation:**

```typescript
// lib/exporters/markdown-exporter.ts
export async function generateMarkdown(playbook: Playbook): Promise<string> {
  let md = `# ${playbook.title}\n\n`

  // Executive Summary
  md += `## Executive Summary\n\n`
  md += `${playbook.content.executiveSummary.overview}\n\n`

  // Key Challenges
  md += `### Key Challenges\n\n`
  playbook.content.executiveSummary.keyChallenges.forEach(challenge => {
    md += `- ${challenge}\n`
  })
  md += `\n`

  // Org Structure
  md += `## Organizational Structure\n\n`
  md += `### Current Team\n\n`
  playbook.content.orgStructure.currentTeam.forEach(role => {
    md += `- **${role.title}** (${role.count})\n`
  })

  return md
}
```

**Notion Export Implementation:**

```typescript
// lib/exporters/notion-exporter.ts
import { Client } from '@notionhq/client'

export async function exportToNotion(playbook: Playbook): Promise<string> {
  const notion = new Client({ auth: process.env.NOTION_API_KEY })

  // Create page
  const page = await notion.pages.create({
    parent: { database_id: process.env.NOTION_DATABASE_ID },
    properties: {
      title: {
        title: [
          {
            text: {
              content: playbook.title
            }
          }
        ]
      }
    }
  })

  // Add sections as blocks
  for (const section of playbook.content.processChecklist) {
    await notion.blocks.children.append(block_id: page.id, {
      children: [
        {
          object: 'block',
          type: 'heading_2',
          heading_2: {
            rich_text: [{
              type: 'text',
              text: { content: section.phase }
            }]
          }
        },
        {
          object: 'block',
          type: 'to_do',
          to_do: {
            rich_text: section.tasks.map(task => ({
              type: 'text',
              text: { content: task.task }
            }))
          }
        }
      ]
    })
  }

  return page.url
}
```

---

## State Diagrams

### Questionnaire State Machine

```
     ┌────────────┐
     │   Start    │
     └─────┬──────┘
           │
           ▼
     ┌────────────┐      invalid      ┌────────────┐
     │  Stage    ├───────────────────▶│   Error    │
     └─────┬──────┘                   └────────────┘
           │ valid
           ▼
     ┌────────────┐
     │  Size     │
     └─────┬──────┘
           │ valid
           ▼
     ┌────────────┐
     │  Industry │
     └─────┬──────┘
           │ valid
           ▼
     ┌────────────┐      skip        ┌────────────┐
     │  Revenue   ├───────────────────▶│   Goals    │
     └─────┬──────┘                   └─────┬──────┘
           │ valid                          │
           ▼                               │
     ┌────────────┐                      │
     │   Goals    │◀─────────────────────┘
     └─────┬──────┘
           │ complete
           ▼
     ┌────────────┐
     │  Submit   │
     └─────┬──────┘
           │
           ▼
     ┌────────────┐
     │ Generating│
     └─────┬──────┘
           │
           ▼
     ┌────────────┐
     │  Playbook │
     └────────────┘
```

### Data Lifecycle

```
┌──────────────┐
│ User Input   │
└──────┬───────┘
       │
       │ 1. Create
       ▼
┌──────────────┐
│ Response     │
└──────┬───────┘
       │
       │ 2. Generate
       ▼
┌──────────────┐
│ Playbook     │
└──────┬───────┘
       │
       ├──────────────────┬────────────────┐
       │                  │                │
       │ 3a. View         │ 3b. Export     │ 3c. Share
       ▼                  ▼                ▼
┌──────────────┐  ┌──────────┐  ┌──────────┐
│ Display      │  │ File     │  │ Public   │
│ in UI        │  │ Download │  │ URL      │
└──────────────┘  └──────────┘  └──────────┘
```

---

## Error Handling Flow

```
┌─────────────────────────────────────────────────────────┐
│                      Error Boundary                    │
└─────────────────────────────────────────────────────────┘
       │
       ├─▶ Questionnaire Error
       │    └─▶ Show inline validation errors
       │    └─▶ Allow correction and resubmit
       │
       ├─▶ Generation Error
       │    └─▶ Display error message
       │    └─▶ Offer retry or manual template selection
       │
       ├─▶ Export Error
       │    └─▶ Show specific format error
       │    └─▶ Suggest alternative export format
       │
       └─▶ Database Error
       │    └─▶ Log to error tracking
       │    └─▶ Show user-friendly message
       │    └─▶ Offer retry mechanism
```

---

## Performance Considerations

### Optimistic UI Updates

```typescript
// Update UI immediately, persist in background
const updateResponse = (field: string, value: any) => {
  // 1. Immediate UI update
  setState(prev => ({
    ...prev,
    responses: { ...prev.responses, [field]: value }
  }))

  // 2. Background persistence (non-blocking)
  saveToSupabase(state).catch(error => {
    // Handle save failure
    toast.error('Failed to save. Please try again.')
  })
}
```

### Streaming for Large Playbooks

```typescript
// Stream sections as they're generated
async function* generatePlaybookStream(
  response: QuestionnaireResponse
): AsyncGenerator<PlaybookSection> {
  yield* generateExecutiveSummary(response)
  yield* generateOrgStructure(response)
  yield* generateKPITracker(response)
  yield* generateProcessChecklist(response)
  yield* generateHiringRoadmap(response)
}

// Usage in component
const [playbook, setPlaybook] = useState<Playbook>({})

for await (const section of generatePlaybookStream(response)) {
  setPlaybook(prev => ({ ...prev, ...section }))
}
```

---

## Security Flow

### Data Validation Pipeline

```
User Input
    │
    ▼
┌───────────────┐
│ Client-Side   │
│ Validation    │
│ (Zod schema)  │
└───────┬───────┘
        │ valid
        ▼
┌───────────────┐
│ Server-Side   │
│ Validation    │
│ (API route)   │
└───────┬───────┘
        │ valid
        ▼
┌───────────────┐
│ Database      │
│ Constraints   │
│ (CHECK)       │
└───────┬───────┘
        │
        ▼
   Store Data
```

### RLS Policy Enforcement

```
Request with JWT Token
        │
        ▼
┌───────────────┐
│ Auth          │
│ Middleware    │
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Extract UID    │
│ from token     │
└───────┬───────┘
        │
        ▼
┌───────────────┐
│ Apply RLS      │
│ Policies       │
└───────┬───────┘
        │
        ▼
   Filtered Data
```

---

## Analytics Flow (Optional)

```
User Action
    │
    ├─▶ Complete step
    │    └─▶ Track step completion
    │
    ├─▶ Generate playbook
    │    └─▶ Track generation event
    │
    ├─▶ Export playbook
    │    └─▶ Track export format
    │
    └─▶ Share playbook
         └─▶ Track share event
```

**Implementation:**

```typescript
// lib/analytics.ts
export function trackEvent(event: string, properties?: Record<string, any>) {
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('event', event, properties)
  }
}

// Usage
trackEvent('questionnaire_completed', {
  stage: response.stage,
  industry: response.industry,
  completion_time: duration
})
```

---

## Data Flow Summary

| Phase | Input | Process | Output | Storage |
|-------|-------|----------|--------|----------|
| **1. Questionnaire** | User selections | Validation, state management | Partial responses | localStorage + Supabase |
| **2. Submission** | Complete responses | Final validation, mark complete | Response record | Supabase (responses table) |
| **3. Generation** | Response data | Template matching, section generation | Playbook content | Supabase (playbooks table) |
| **4. Viewing** | Playbook ID | Fetch, render sections | UI components | Client state |
| **5. Export** | Playbook content | Format conversion | File/URL | Browser download/Notion API |

---

**End of Data Flow Documentation**
