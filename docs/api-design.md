# API Design

## Overview

The API layer follows **RESTful conventions** with **Next.js API Routes**. All endpoints use **HTTP standard methods** and return **JSON responses**. Authentication uses **Supabase JWT tokens** via HTTP-only cookies.

## Base URL

```
Development: http://localhost:3000/api
Production: https://yourdomain.com/api
```

## Authentication

### Auth Flow

```
Client Request → Supabase Auth → JWT Token
                           │
                           ▼
                    HTTP-only Cookie
                           │
                           ▼
              Middleware Validation
                           │
                           ├─▶ Valid → API Handler
                           │
                           └─▶ Invalid → 401 Unauthorized
```

### Middleware

```typescript
// middleware.ts
import { createMiddlewareClient } from '@supabase/auth-helpers-nextjs'
import { NextResponse } from 'next/server'

export async function middleware(req: NextRequest) {
  const res = NextResponse.next()
  const supabase = createMiddlewareClient({ req, res })

  const { data: { session } } = await supabase.auth.getSession()

  // Protect API routes (optional - can be public)
  if (req.nextUrl.pathname.startsWith('/api/protected') && !session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  return res
}

export const config = {
  matcher: '/api/:path*',
}
```

---

## Endpoints

### Questionnaire Endpoints

#### Submit Questionnaire Response

**POST** `/api/questionnaire`

Creates or updates a questionnaire response.

**Request:**
```http
POST /api/questionnaire HTTP/1.1
Content-Type: application/json

{
  "stage": "startup",
  "company_size": "11-50",
  "industry": "Technology",
  "revenue_range": "100k-500k",
  "growth_goals": ["increase-revenue", "expand-team"],
  "metadata": {
    "source": "web",
    "completionTime": 120
  }
}
```

**Response (201 Created):**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "stage": "startup",
    "company_size": "11-50",
    "industry": "Technology",
    "revenue_range": "100k-500k",
    "growth_goals": ["increase-revenue", "expand-team"],
    "is_complete": false,
    "created_at": "2026-03-31T12:00:00Z",
    "updated_at": "2026-03-31T12:00:00Z"
  }
}
```

**Error Responses:**
```http
HTTP/1.1 400 Bad Request
{
  "success": false,
  "error": "Validation error",
  "details": {
    "stage": ["Invalid stage. Must be: startup, growth, or scale"]
  }
}
```

**Implementation:**
```typescript
// app/api/questionnaire/route.ts
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs'
import { NextRequest, NextResponse } from 'next/server'
import { ResponseSchema } from '@/types/database'

export async function POST(req: NextRequest) {
  const supabase = createRouteHandlerClient({ req })

  try {
    const body = await req.json()

    // Validate
    const validated = ResponseSchema.omit({ id: true, created_at: true, updated_at: true })
      .parse(body)

    // Get user session (optional)
    const { data: { session } } = await supabase.auth.getSession()

    // Insert/update
    const { data, error } = await supabase
      .from('responses')
      .upsert({
        profile_id: session?.user?.id || null,
        ...validated,
        updated_at: new Date().toISOString()
      })
      .select()
      .single()

    if (error) throw error

    return NextResponse.json({ success: true, data }, { status: 201 })
  } catch (error) {
    return NextResponse.json(
      {
        success: false,
        error: error.message,
        details: error.errors || null
      },
      { status: 400 }
    )
  }
}
```

---

#### Get Questionnaire Response

**GET** `/api/questionnaire/:id`

Retrieves a saved questionnaire response.

**Request:**
```http
GET /api/questionnaire/550e8400-e29b-41d4-a716-446655440000 HTTP/1.1
```

**Response (200 OK):**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "profile_id": "user-uuid",
    "stage": "startup",
    "company_size": "11-50",
    "industry": "Technology",
    "revenue_range": "100k-500k",
    "growth_goals": ["increase-revenue", "expand-team"],
    "is_complete": true,
    "created_at": "2026-03-31T12:00:00Z",
    "updated_at": "2026-03-31T12:00:00Z"
  }
}
```

**Error Response (404 Not Found):**
```http
HTTP/1.1 404 Not Found
{
  "success": false,
  "error": "Response not found"
}
```

**Implementation:**
```typescript
// app/api/questionnaire/[id]/route.ts
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs'
import { NextRequest, NextResponse } from 'next/server'

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const supabase = createRouteHandlerClient({ req })

  try {
    // Get user session
    const { data: { session } } = await supabase.auth.getSession()

    // Fetch response
    const { data, error } = await supabase
      .from('responses')
      .select('*')
      .eq('id', params.id)
      .single()

    if (error) throw error

    // Check ownership (if auth enabled)
    if (data.profile_id && data.profile_id !== session?.user?.id) {
      return NextResponse.json(
        { success: false, error: 'Forbidden' },
        { status: 403 }
      )
    }

    return NextResponse.json({ success: true, data })
  } catch (error) {
    return NextResponse.json(
      { success: false, error: error.message },
      { status: error.code === 'PGRST116' ? 404 : 500 }
    )
  }
}
```

---

#### Complete Questionnaire

**PATCH** `/api/questionnaire/:id/complete`

Marks questionnaire as complete and triggers playbook generation.

**Request:**
```http
PATCH /api/questionnaire/550e8400-e29b-41d4-a716-446655440000/complete HTTP/1.1
Content-Type: application/json

{
  "final_data": {
    "revenue_range": "500k-1m",
    "growth_goals": ["increase-revenue", "expand-team", "raise-capital"]
  }
}
```

**Response (200 OK):**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "is_complete": true,
    "playbook_id": "playbook-uuid"
  }
}
```

---

### Playbook Endpoints

#### Generate Playbook

**POST** `/api/playbooks/generate`

Generates a playbook from questionnaire responses.

**Request:**
```http
POST /api/playbooks/generate HTTP/1.1
Content-Type: application/json

{
  "response_id": "550e8400-e29b-41d4-a716-446655440000",
  "template_id": "template-uuid", // optional
  "custom_sections": {} // optional
}
```

**Response (201 Created):**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "playbook-uuid",
    "response_id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Scaling Playbook: Tech Startup (Growth Stage)",
    "content": {
      "executiveSummary": { ... },
      "orgStructure": { ... },
      "kpiTracker": { ... },
      "processChecklist": [ ... ],
      "hiringRoadmap": [ ... ]
    },
    "format": "structured",
    "template_version": "1.0",
    "created_at": "2026-03-31T12:00:00Z"
  }
}
```

**Error Response (400 Bad Request):**
```http
HTTP/1.1 400 Bad Request
{
  "success": false,
  "error": "Response not found or incomplete"
}
```

**Implementation:**
```typescript
// app/api/playbooks/generate/route.ts
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs'
import { NextRequest, NextResponse } from 'next/server'
import { generatePlaybook } from '@/lib/generators/playbook-generator'

export async function POST(req: NextRequest) {
  const supabase = createRouteHandlerClient({ req })

  try {
    const { response_id, template_id, custom_sections } = await req.json()

    // Fetch response
    const { data: response, error: responseError } = await supabase
      .from('responses')
      .select('*')
      .eq('id', response_id)
      .single()

    if (responseError || !response?.is_complete) {
      throw new Error('Response not found or incomplete')
    }

    // Generate playbook
    const playbook = await generatePlaybook(response, template_id)

    // Merge custom sections
    if (custom_sections) {
      playbook.content = { ...playbook.content, ...custom_sections }
    }

    // Save to database
    const { data: saved, error: saveError } = await supabase
      .from('playbooks')
      .insert({
        response_id,
        title: generateTitle(response),
        content: playbook,
        format: 'structured'
      })
      .select()
      .single()

    if (saveError) throw saveError

    return NextResponse.json(
      { success: true, data: saved },
      { status: 201 }
    )
  } catch (error) {
    return NextResponse.json(
      { success: false, error: error.message },
      { status: 400 }
    )
  }
}

function generateTitle(response: QuestionnaireResponse): string {
  return `Scaling Playbook: ${response.industry} (${response.stage} stage)`
}
```

---

#### Get Playbook

**GET** `/api/playbooks/:id`

Retrieves a generated playbook.

**Request:**
```http
GET /api/playbooks/playbook-uuid HTTP/1.1
```

**Response (200 OK):**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "playbook-uuid",
    "response_id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "Scaling Playbook: Tech Startup (Growth Stage)",
    "content": { ... },
    "format": "structured",
    "created_at": "2026-03-31T12:00:00Z",
    "updated_at": "2026-03-31T12:00:00Z"
  }
}
```

---

#### Export Playbook

**GET** `/api/playbooks/:id/export?format=pdf|markdown|notion`

Exports playbook in specified format.

**Request:**
```http
GET /api/playbooks/playbook-uuid/export?format=pdf HTTP/1.1
```

**Response (200 OK):**
```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="scaling-playbook.pdf"

[Binary PDF data]
```

**For Markdown:**
```http
HTTP/1.1 200 OK
Content-Type: text/markdown
Content-Disposition: attachment; filename="scaling-playbook.md"

# Scaling Playbook: Tech Startup...

## Executive Summary
...
```

**For Notion:**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": {
    "notion_url": "https://notion.so/...",
    "page_id": "page-uuid"
  }
}
```

**Implementation:**
```typescript
// app/api/playbooks/[id]/export/route.ts
import { createRouteHandlerClient } from '@supabase/auth-helpers-nextjs'
import { NextRequest, NextResponse } from 'next/server'
import { PDFExporter } from '@/lib/exporters/pdf-exporter'
import { MarkdownExporter } from '@/lib/exporters/markdown-exporter'
import { NotionExporter } from '@/lib/exporters/notion-exporter'

export async function GET(
  req: NextRequest,
  { params }: { params: { id: string } }
) {
  const supabase = createRouteHandlerClient({ req })
  const format = req.nextUrl.searchParams.get('format') || 'pdf'

  try {
    // Fetch playbook
    const { data: playbook, error } = await supabase
      .from('playbooks')
      .select('*')
      .eq('id', params.id)
      .single()

    if (error) throw error

    // Export based on format
    switch (format) {
      case 'pdf':
        const pdf = await PDFExporter.generate(playbook)
        return new NextResponse(pdf, {
          headers: {
            'Content-Type': 'application/pdf',
            'Content-Disposition': `attachment; filename="${playbook.title}.pdf"`
          }
        })

      case 'markdown':
        const md = await MarkdownExporter.generate(playbook)
        return new NextResponse(md, {
          headers: {
            'Content-Type': 'text/markdown',
            'Content-Disposition': `attachment; filename="${playbook.title}.md"`
          }
        })

      case 'notion':
        const notionUrl = await NotionExporter.export(playbook)
        return NextResponse.json({
          success: true,
          data: { notion_url }
        })

      default:
        return NextResponse.json(
          { error: 'Invalid format' },
          { status: 400 }
        )
    }
  } catch (error) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

---

### Template Endpoints

#### List Templates

**GET** `/api/templates?category=industry&public=true`

Lists available templates.

**Request:**
```http
GET /api/templates?category=industry&public=true HTTP/1.1
```

**Response (200 OK):**
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "success": true,
  "data": [
    {
      "id": "template-uuid",
      "name": "Tech Startup Template",
      "description": "Playbook template for technology startups",
      "category": "industry",
      "is_public": true,
      "version": "1.0"
    }
  ],
  "meta": {
    "total": 1,
    "page": 1,
    "per_page": 20
  }
}
```

---

#### Create Template

**POST** `/api/templates`

Creates a custom template (requires auth).

**Request:**
```http
POST /api/templates HTTP/1.1
Content-Type: application/json

{
  "name": "My Custom Template",
  "description": "Industry-specific playbook",
  "category": "custom",
  "content": {
    "sections": [...],
    "variables": [...],
    "rules": [...]
  },
  "is_public": false
}
```

**Response (201 Created):**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "data": {
    "id": "new-template-uuid",
    "profile_id": "user-uuid",
    "name": "My Custom Template",
    "description": "Industry-specific playbook",
    "category": "custom",
    "content": { ... },
    "is_public": false,
    "version": "1.0",
    "created_at": "2026-03-31T12:00:00Z"
  }
}
```

---

## Error Responses

All endpoints follow consistent error response format:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "success": false,
  "error": "Error message",
  "details": {
    "field": ["Specific error details"]
  }
}
```

### Common Error Codes

| Status | Error | Description |
|--------|-------|-------------|
| 400 | Validation Error | Invalid request data |
| 401 | Unauthorized | Missing or invalid auth |
| 403 | Forbidden | Resource access denied |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |

---

## Rate Limiting

### Strategy

```typescript
// lib/rate-limit.ts
import { LRUCache } from 'lru-cache'

const rateLimit = new LRUCache({
  max: 500,
  ttl: 60000, // 1 minute
})

export async function checkRateLimit(
  identifier: string,
  limit: number = 100
): Promise<boolean> {
  const count = (rateLimit.get(identifier) as number) || 0

  if (count >= limit) {
    return false
  }

  rateLimit.set(identifier, count + 1)
  return true
}

// Usage in API route
const allowed = await checkRateLimit(
  req.ip ?? 'anonymous',
  100 // requests per minute
)

if (!allowed) {
  return NextResponse.json(
    { error: 'Too many requests' },
    { status: 429 }
  )
}
```

### Rate Limits

| Endpoint | Limit | Window |
|----------|-------|--------|
| Questionnaire submit | 10/minute | 1 minute |
| Playbook generate | 20/minute | 1 minute |
| Export | 30/minute | 1 minute |
| Template operations | 50/minute | 1 minute |

---

## TypeScript Types

### Request/Response Types

```typescript
// types/api.ts
export interface ApiResponse<T> {
  success: boolean
  data?: T
  error?: string
  details?: Record<string, any>
  meta?: {
    total?: number
    page?: number
    per_page?: number
  }
}

export interface QuestionnaireRequest {
  stage: 'startup' | 'growth' | 'scale'
  company_size: '1-10' | '11-50' | '51-200' | '200+'
  industry: string
  revenue_range?: string
  growth_goals: string[]
  metadata?: Record<string, any>
}

export interface PlaybookRequest {
  response_id: string
  template_id?: string
  custom_sections?: Record<string, any>
}

export interface ExportRequest {
  format: 'pdf' | 'markdown' | 'notion'
}
```

---

## Webhooks (Optional)

### Webhook Events

```typescript
// app/api/webhooks/route.ts
export async function POST(req: NextRequest) {
  const signature = req.headers.get('x-webhook-signature')
  const payload = await req.json()

  // Verify signature
  if (!verifySignature(payload, signature)) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 })
  }

  // Handle event
  switch (payload.event) {
    case 'playbook.created':
      await handlePlaybookCreated(payload.data)
      break
    case 'playbook.exported':
      await handlePlaybookExported(payload.data)
      break
  }

  return NextResponse.json({ received: true })
}
```

---

## Testing

### API Testing with cURL

```bash
# Submit questionnaire
curl -X POST http://localhost:3000/api/questionnaire \
  -H "Content-Type: application/json" \
  -d '{
    "stage": "startup",
    "company_size": "11-50",
    "industry": "Technology",
    "growth_goals": ["increase-revenue"]
  }'

# Generate playbook
curl -X POST http://localhost:3000/api/playbooks/generate \
  -H "Content-Type: application/json" \
  -d '{
    "response_id": "response-uuid"
  }'

# Export playbook
curl -X GET "http://localhost:3000/api/playbooks/playbook-uuid/export?format=pdf" \
  --output playbook.pdf
```

---

**Next:** See [Components](./components.md) for component breakdown and structure.
