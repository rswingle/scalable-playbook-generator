# Component Architecture

## Overview

The component architecture follows a **modular, composable design** with clear separation between UI, logic, and data. Components are organized by **feature** and use **shadcn/ui** as the foundation.

## Component Hierarchy

```
AppLayout
├── Navigation
├── MainContent
│   ├── LandingPage
│   ├── QuestionnaireWizard
│   │   ├── StepIndicator
│   │   ├── FormStep (abstract)
│   │   │   ├── BusinessStageStep
│   │   │   ├── CompanySizeStep
│   │   │   ├── IndustryStep
│   │   │   ├── RevenueStep
│   │   │   └── GrowthGoalsStep
│   │   └── FormActions
│   └── PlaybookViewer
│       ├── PlaybookHeader
│       ├── PlaybookContent
│       │   ├── ExecutiveSummary
│       │   ├── OrgStructure
│       │   ├── KPITracker
│       │   ├── ProcessChecklist
│       │   └── HiringRoadmap
│       └── PlaybookActions
│           ├── ShareButton
│           ├── ExportButton
│           └── RegenerateButton
└── Footer
```

## Component Types

### 1. Layout Components

#### AppLayout

Main application wrapper with navigation and footer.

**Location:** `components/layout/app-layout.tsx`

**Responsibilities:**
- Render navigation header
- Provide page container
- Render footer
- Manage global state (theme, auth)

**Props:**
```typescript
interface AppLayoutProps {
  children: React.ReactNode
  session?: Session | null
}
```

**Example:**
```typescript
export function AppLayout({ children, session }: AppLayoutProps) {
  return (
    <div className="min-h-screen flex flex-col">
      <Navigation session={session} />
      <main className="flex-1">{children}</main>
      <Footer />
    </div>
  )
}
```

---

#### Navigation

Site navigation header.

**Location:** `components/layout/navigation.tsx`

**Features:**
- Logo and branding
- Navigation links
- User menu (if auth enabled)
- Mobile responsive

**Example:**
```typescript
export function Navigation({ session }: { session?: Session }) {
  return (
    <nav className="border-b bg-background">
      <div className="container mx-auto px-4 py-4 flex items-center justify-between">
        <Link href="/" className="flex items-center space-x-2">
          <Logo className="h-8 w-8" />
          <span className="font-bold text-xl">Playbook Generator</span>
        </Link>

        <div className="flex items-center space-x-4">
          <Link href="/questionnaire">
            <Button variant="ghost">Create Playbook</Button>
          </Link>
          {session ? (
            <UserMenu user={session.user} />
          ) : (
            <Button asChild>
              <Link href="/auth/signin">Sign In</Link>
            </Button>
          )}
        </div>
      </div>
    </nav>
  )
}
```

---

### 2. Questionnaire Components

#### QuestionnaireWizard

Multi-step form wizard container.

**Location:** `components/questionnaire/questionnaire-wizard.tsx`

**Responsibilities:**
- Manage form state
- Handle step navigation
- Validate and save progress
- Coordinate step components

**Props:**
```typescript
interface QuestionnaireWizardProps {
  initialStep?: number
  responseId?: string
  onComplete: (responseId: string) => void
}
```

**Example:**
```typescript
'use client'

export function QuestionnaireWizard({ initialStep = 0, responseId, onComplete }: QuestionnaireWizardProps) {
  const [currentStep, setCurrentStep] = useState(initialStep)
  const [responses, setResponses] = useState<Partial<QuestionnaireResponse>>({})
  const [isSubmitting, setIsSubmitting] = useState(false)

  const steps = [
    { id: 'stage', title: 'Business Stage', component: BusinessStageStep },
    { id: 'size', title: 'Company Size', component: CompanySizeStep },
    { id: 'industry', title: 'Industry', component: IndustryStep },
    { id: 'revenue', title: 'Revenue (Optional)', component: RevenueStep },
    { id: 'goals', title: 'Growth Goals', component: GrowthGoalsStep },
  ]

  const handleNext = async (data: any) => {
    setResponses(prev => ({ ...prev, ...data }))
    await saveProgress({ ...responses, ...data })

    if (currentStep < steps.length - 1) {
      setCurrentStep(prev => prev + 1)
    } else {
      await handleSubmit()
    }
  }

  const handleBack = () => {
    setCurrentStep(prev => Math.max(0, prev - 1))
  }

  const handleSubmit = async () => {
    setIsSubmitting(true)
    const result = await submitQuestionnaire(responses)
    onComplete(result.id)
    setIsSubmitting(false)
  }

  const currentStepData = steps[currentStep]

  return (
    <div className="container mx-auto px-4 py-8 max-w-3xl">
      <StepIndicator steps={steps} currentStep={currentStep} />

      <Card className="mt-6">
        <CardContent className="pt-6">
          <currentStepData.component
            data={responses}
            onNext={handleNext}
            onBack={handleBack}
            isLastStep={currentStep === steps.length - 1}
            isSubmitting={isSubmitting}
          />
        </CardContent>
      </Card>
    </div>
  )
}
```

---

#### StepIndicator

Visual progress indicator showing wizard steps.

**Location:** `components/questionnaire/step-indicator.tsx`

**Props:**
```typescript
interface StepIndicatorProps {
  steps: Array<{ id: string; title: string }>
  currentStep: number
}
```

**Example:**
```typescript
export function StepIndicator({ steps, currentStep }: StepIndicatorProps) {
  return (
    <div className="flex items-center justify-between mb-8">
      {steps.map((step, index) => (
        <div key={step.id} className="flex items-center flex-1">
          <div
            className={cn(
              "flex items-center justify-center w-8 h-8 rounded-full border-2 font-semibold text-sm",
              index <= currentStep
                ? "border-primary bg-primary text-primary-foreground"
                : "border-muted bg-muted text-muted-foreground"
            )}
          >
            {index + 1}
          </div>
          <div className="ml-2 text-sm font-medium hidden sm:block">
            {step.title}
          </div>
          {index < steps.length - 1 && (
            <div className="flex-1 h-0.5 bg-muted mx-4" />
          )}
        </div>
      ))}
    </div>
  )
}
```

---

#### FormStep (Abstract)

Base component for individual questionnaire steps.

**Location:** `components/questionnaire/steps/form-step.tsx`

**Props:**
```typescript
interface FormStepProps {
  data: Partial<QuestionnaireResponse>
  onNext: (data: any) => void
  onBack: () => void
  isLastStep: boolean
  isSubmitting: boolean
}
```

**Example Implementation (BusinessStageStep):**
```typescript
export function BusinessStageStep({ data, onNext, onBack, isLastStep, isSubmitting }: FormStepProps) {
  const [selected, setSelected] = useState(data.stage || null)

  const handleSubmit = () => {
    if (!selected) return
    onNext({ stage: selected })
  }

  return (
    <div className="space-y-6">
      <div>
        <h2 className="text-2xl font-bold mb-2">What stage is your business?</h2>
        <p className="text-muted-foreground">
          This helps us tailor the playbook to your current situation.
        </p>
      </div>

      <RadioGroup value={selected} onValueChange={setSelected}>
        <div className="space-y-3">
          {STAGES.map(stage => (
            <div key={stage.value} className="flex items-center space-x-2">
              <RadioGroupItem value={stage.value} id={stage.value} />
              <Label htmlFor={stage.value} className="flex-1 cursor-pointer">
                <div className="font-semibold">{stage.label}</div>
                <div className="text-sm text-muted-foreground">
                  {stage.description}
                </div>
              </Label>
            </div>
          ))}
        </div>
      </RadioGroup>

      <FormActions
        onBack={onBack}
        onNext={handleSubmit}
        isLastStep={isLastStep}
        isSubmitting={isSubmitting}
        canNext={!!selected}
      />
    </div>
  )
}

const STAGES = [
  {
    value: 'startup',
    label: 'Startup',
    description: '0-2 years in business, focused on product-market fit'
  },
  {
    value: 'growth',
    label: 'Growth',
    description: '2-5 years in business, scaling operations and team'
  },
  {
    value: 'scale',
    description: '5+ years in business, optimizing for efficiency and expansion'
  }
]
```

---

#### FormActions

Navigation buttons for wizard steps.

**Location:** `components/questionnaire/form-actions.tsx`

**Props:**
```typescript
interface FormActionsProps {
  onBack?: () => void
  onNext: () => void
  isLastStep: boolean
  isSubmitting: boolean
  canNext: boolean
}
```

**Example:**
```typescript
export function FormActions({ onBack, onNext, isLastStep, isSubmitting, canNext }: FormActionsProps) {
  return (
    <div className="flex justify-between pt-6">
      <Button
        variant="outline"
        onClick={onBack}
        disabled={!onBack}
      >
        Back
      </Button>

      <Button
        onClick={onNext}
        disabled={!canNext || isSubmitting}
      >
        {isSubmitting ? (
          <>
            <Loader2 className="mr-2 h-4 w-4 animate-spin" />
            Submitting...
          </>
        ) : (
          <>
            {isLastStep ? 'Generate Playbook' : 'Next'}
            <ArrowRight className="ml-2 h-4 w-4" />
          </>
        )}
      </Button>
    </div>
  )
}
```

---

### 3. Playbook Components

#### PlaybookViewer

Main container for displaying generated playbooks.

**Location:** `components/playbook/playbook-viewer.tsx`

**Responsibilities:**
- Fetch playbook data
- Render playbook sections
- Handle exports
- Manage share settings

**Props:**
```typescript
interface PlaybookViewerProps {
  playbookId: string
}
```

**Example:**
```typescript
'use client'

export function PlaybookViewer({ playbookId }: PlaybookViewerProps) {
  const [playbook, setPlaybook] = useState<Playbook | null>(null)
  const [loading, setLoading] = useState(true)
  const [showExport, setShowExport] = useState(false)

  useEffect(() => {
    fetchPlaybook(playbookId).then(data => {
      setPlaybook(data)
      setLoading(false)
    })
  }, [playbookId])

  if (loading) {
    return <PlaybookSkeleton />
  }

  if (!playbook) {
    return <PlaybookNotFound />
  }

  return (
    <div className="container mx-auto px-4 py-8 max-w-4xl">
      <PlaybookHeader
        playbook={playbook}
        onExport={() => setShowExport(true)}
      />

      <div className="mt-8 space-y-8">
        <ExecutiveSummary content={playbook.content.executiveSummary} />
        <OrgStructure content={playbook.content.orgStructure} />
        <KPITracker content={playbook.content.kpiTracker} />
        <ProcessChecklist content={playbook.content.processChecklist} />
        <HiringRoadmap content={playbook.content.hiringRoadmap} />
      </div>

      <ExportDialog
        open={showExport}
        onClose={() => setShowExport(false)}
        playbook={playbook}
      />
    </div>
  )
}
```

---

#### PlaybookHeader

Header section with title and actions.

**Location:** `components/playbook/playbook-header.tsx`

**Props:**
```typescript
interface PlaybookHeaderProps {
  playbook: Playbook
  onExport: () => void
}
```

**Example:**
```typescript
export function PlaybookHeader({ playbook, onExport }: PlaybookHeaderProps) {
  return (
    <div className="space-y-4">
      <div>
        <div className="flex items-center space-x-2 text-sm text-muted-foreground">
          <Calendar className="h-4 w-4" />
          <span>
            Created {format(new Date(playbook.created_at), 'PPP')}
          </span>
        </div>
      </div>

      <h1 className="text-4xl font-bold">{playbook.title}</h1>

      <div className="flex items-center space-x-2">
        <Button variant="outline" size="sm" onClick={onExport}>
          <Download className="mr-2 h-4 w-4" />
          Export
        </Button>

        <Button variant="outline" size="sm">
          <Share2 className="mr-2 h-4 w-4" />
          Share
        </Button>

        <Button variant="outline" size="sm">
          <RefreshCw className="mr-2 h-4 w-4" />
          Regenerate
        </Button>
      </div>
    </div>
  )
}
```

---

#### Section Components

**ExecutiveSummary**
```typescript
interface ExecutiveSummaryProps {
  content: PlaybookContent['executiveSummary']
}

export function ExecutiveSummary({ content }: ExecutiveSummaryProps) {
  return (
    <SectionCard title="Executive Summary">
      <div className="prose max-w-none">
        <p className="text-lg leading-relaxed">{content.overview}</p>

        <div className="mt-6">
          <h3 className="text-xl font-semibold mb-3">Key Challenges</h3>
          <ul className="space-y-2">
            {content.keyChallenges.map((challenge, i) => (
              <li key={i} className="flex items-start">
                <AlertCircle className="mr-2 h-5 w-5 text-orange-500 mt-0.5" />
                <span>{challenge}</span>
              </li>
            ))}
          </ul>
        </div>

        <div className="mt-6">
          <h3 className="text-xl font-semibold mb-3">Top Priorities</h3>
          <ol className="space-y-2">
            {content.priorities.map((priority, i) => (
              <li key={i} className="flex items-start">
                <Badge className="mr-2 mt-1">{i + 1}</Badge>
                <span>{priority}</span>
              </li>
            ))}
          </ol>
        </div>
      </div>
    </SectionCard>
  )
}
```

**KPITracker**
```typescript
export function KPITracker({ content }: KPITrackerProps) {
  const [values, setValues] = useState<Record<string, number>>({})

  return (
    <SectionCard title="KPI Tracker">
      <div className="space-y-6">
        <p className="text-muted-foreground">
          Track these key metrics to monitor your progress.
        </p>

        <Table>
          <TableHeader>
            <TableRow>
              <TableHead>Metric</TableHead>
              <TableHead>Category</TableHead>
              <TableHead>Target</TableHead>
              <TableHead>Current</TableHead>
              <TableHead>Progress</TableHead>
            </TableRow>
          </TableHeader>
          <TableBody>
            {content.metrics.map((metric, i) => (
              <TableRow key={i}>
                <TableCell className="font-medium">
                  {metric.name}
                </TableCell>
                <TableCell>
                  <Badge variant="outline">{metric.category}</Badge>
                </TableCell>
                <TableCell>
                  {metric.target} {metric.unit}
                </TableCell>
                <TableCell>
                  <Input
                    type="number"
                    value={values[metric.name] || metric.current || ''}
                    onChange={(e) => setValues({
                      ...values,
                      [metric.name]: parseFloat(e.target.value)
                    })}
                    className="w-24"
                  />
                </TableCell>
                <TableCell>
                  <Progress
                    value={
                      ((values[metric.name] || metric.current || 0) / metric.target) * 100
                    }
                    className="w-24"
                  />
                </TableCell>
              </TableRow>
            ))}
          </TableBody>
        </Table>

        <div className="flex justify-end">
          <Button size="sm">
            <Save className="mr-2 h-4 w-4" />
            Save Progress
          </Button>
        </div>
      </div>
    </SectionCard>
  )
}
```

---

### 4. Export Components

#### ExportDialog

Modal for selecting export format.

**Location:** `components/export/export-dialog.tsx`

**Props:**
```typescript
interface ExportDialogProps {
  open: boolean
  onClose: () => void
  playbook: Playbook
}
```

**Example:**
```typescript
export function ExportDialog({ open, onClose, playbook }: ExportDialogProps) {
  const [format, setFormat] = useState<'pdf' | 'markdown' | 'notion'>('pdf')
  const [isExporting, setIsExporting] = useState(false)

  const handleExport = async () => {
    setIsExporting(true)
    try {
      const url = `/api/playbooks/${playbook.id}/export?format=${format}`
      window.open(url, '_blank')
      onClose()
    } catch (error) {
      console.error('Export failed:', error)
    } finally {
      setIsExporting(false)
    }
  }

  return (
    <Dialog open={open} onOpenChange={onClose}>
      <DialogContent className="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>Export Playbook</DialogTitle>
          <DialogDescription>
            Choose your preferred export format.
          </DialogDescription>
        </DialogHeader>

        <div className="space-y-4 py-4">
          <RadioGroup value={format} onValueChange={(v: any) => setFormat(v)}>
            <div className="space-y-3">
              <div className="flex items-center space-x-2">
                <RadioGroupItem value="pdf" id="pdf" />
                <Label htmlFor="pdf" className="flex-1 cursor-pointer">
                  <div className="flex items-center space-x-2">
                    <FileText className="h-5 w-5" />
                    <div>
                      <div className="font-semibold">PDF Document</div>
                      <div className="text-sm text-muted-foreground">
                        Professional formatted document
                      </div>
                    </div>
                  </div>
                </Label>
              </div>

              <div className="flex items-center space-x-2">
                <RadioGroupItem value="markdown" id="markdown" />
                <Label htmlFor="markdown" className="flex-1 cursor-pointer">
                  <div className="flex items-center space-x-2">
                    <Code className="h-5 w-5" />
                    <div>
                      <div className="font-semibold">Markdown</div>
                      <div className="text-sm text-muted-foreground">
                        Raw markdown file for documentation tools
                      </div>
                    </div>
                  </div>
                </Label>
              </div>

              <div className="flex items-center space-x-2">
                <RadioGroupItem value="notion" id="notion" />
                <Label htmlFor="notion" className="flex-1 cursor-pointer">
                  <div className="flex items-center space-x-2">
                    <ExternalLink className="h-5 w-5" />
                    <div>
                      <div className="font-semibold">Notion</div>
                      <div className="text-sm text-muted-foreground">
                        Export directly to Notion workspace
                      </div>
                    </div>
                  </div>
                </Label>
              </div>
            </div>
          </RadioGroup>
        </div>

        <DialogFooter>
          <Button variant="outline" onClick={onClose}>
            Cancel
          </Button>
          <Button onClick={handleExport} disabled={isExporting}>
            {isExporting ? (
              <>
                <Loader2 className="mr-2 h-4 w-4 animate-spin" />
                Exporting...
              </>
            ) : (
              <>
                <Download className="mr-2 h-4 w-4" />
                Export
              </>
            )}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

---

### 5. UI Components (shadcn/ui)

Base UI components extended from shadcn/ui.

#### SectionCard

Reusable card wrapper for playbook sections.

**Location:** `components/ui/section-card.tsx`

```typescript
interface SectionCardProps {
  title: string
  children: React.ReactNode
  actions?: React.ReactNode
}

export function SectionCard({ title, children, actions }: SectionCardProps) {
  return (
    <Card>
      <CardHeader>
        <div className="flex items-center justify-between">
          <CardTitle className="text-2xl">{title}</CardTitle>
          {actions}
        </div>
      </CardHeader>
      <CardContent>{children}</CardContent>
    </Card>
  )
}
```

---

## State Management

### Custom Hooks

#### useQuestionnaire

Manages questionnaire form state.

**Location:** `hooks/use-questionnaire.ts`

```typescript
export function useQuestionnaire(responseId?: string) {
  const [state, setState] = useState<QuestionnaireState>({
    currentStep: 0,
    responses: {},
    isComplete: false,
    savedId: responseId
  })

  const nextStep = () => {
    setState(prev => ({ ...prev, currentStep: prev.currentStep + 1 }))
  }

  const prevStep = () => {
    setState(prev => ({ ...prev, currentStep: Math.max(0, prev.currentStep - 1) }))
  }

  const updateResponse = (field: string, value: any) => {
    setState(prev => ({
      ...prev,
      responses: { ...prev.responses, [field]: value }
    }))
  }

  const saveProgress = async () => {
    const result = await saveToSupabase(state.responses)
    if (result) {
      setState(prev => ({ ...prev, savedId: result.id }))
    }
  }

  const submit = async () => {
    const result = await submitQuestionnaire(state.responses)
    setState(prev => ({ ...prev, isComplete: true, savedId: result.id }))
    return result.id
  }

  return {
    ...state,
    nextStep,
    prevStep,
    updateResponse,
    saveProgress,
    submit
  }
}
```

---

#### usePlaybook

Manages playbook operations.

**Location:** `hooks/use-playbook.ts`

```typescript
export function usePlaybook(playbookId: string) {
  const [state, setState] = useState<PlaybookState>({
    playbook: null,
    isGenerating: false,
    error: null
  })

  const fetch = async () => {
    const data = await getPlaybook(playbookId)
    setState({ playbook: data, isGenerating: false, error: null })
  }

  const generate = async (responseId: string) => {
    setState({ playbook: null, isGenerating: true, error: null })
    try {
      const data = await generatePlaybook(responseId)
      setState({ playbook: data, isGenerating: false, error: null })
      return data
    } catch (error) {
      setState({ playbook: null, isGenerating: false, error })
    }
  }

  const export = async (format: string) => {
    const url = await exportPlaybook(state.playbook!.id, format)
    return url
  }

  useEffect(() => {
    if (playbookId) {
      fetch()
    }
  }, [playbookId])

  return {
    ...state,
    fetch,
    generate,
    export
  }
}
```

---

## Component Patterns

### 1. Compound Components

Related components that work together.

```typescript
// Usage
<ProcessChecklist content={checklist}>
  <ProcessChecklist.Section phase="Planning" />
  <ProcessChecklist.Section phase="Execution" />
</ProcessChecklist>

// Implementation
<ProcessChecklist>
  {({ content }) => (
    <>
      {content.map((section, i) => (
        <ProcessChecklist.Section key={i} {...section} />
      ))}
    </>
  )}
</ProcessChecklist>
```

### 2. Render Props

Pass rendering logic to children.

```typescript
<KPITracker content={kpi}>
  {({ metrics, onUpdate }) => (
    <Table>
      {metrics.map(metric => (
        <KPIRow
          key={metric.name}
          metric={metric}
          onUpdate={onUpdate}
        />
      ))}
    </Table>
  )}
</KPITracker>
```

### 3. Headless Components

Logic separated from UI.

```typescript
const { usePlaybookForm } = createPlaybookFormStore()

function PlaybookForm() {
  const { register, handleSubmit, errors } = usePlaybookForm()

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('title')} />
      {errors.title && <ErrorMessage>{errors.title}</ErrorMessage>}
    </form>
  )
}
```

---

## Performance Optimization

### Code Splitting

```typescript
// Lazy load export dialog
const ExportDialog = dynamic(() => import('./export-dialog'), {
  loading: () => <ExportDialogSkeleton />
})
```

### Memoization

```typescript
const KPITracker = memo(function KPITracker({ content }: KPITrackerProps) {
  // Only re-render if content changes
  return <div>...</div>
})
```

### Virtualization

For long lists (e.g., checklist items):

```typescript
import { useVirtualizer } from '@tanstack/react-virtual'

function Checklist({ items }: { items: ChecklistItem[] }) {
  const parentRef = useRef<HTMLDivElement>(null)

  const rowVirtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50,
  })

  return (
    <div ref={parentRef} style={{ height: '400px', overflow: 'auto' }}>
      <div style={{ height: `${rowVirtualizer.getTotalSize()}px` }}>
        {rowVirtualizer.getVirtualItems().map(virtualRow => (
          <div key={virtualRow.index} style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${virtualRow.start}px)` }}>
            <ChecklistItem item={items[virtualRow.index]} />
          </div>
        ))}
      </div>
    </div>
  )
}
```

---

## Testing Components

### Unit Tests

```typescript
describe('QuestionnaireWizard', () => {
  it('should navigate to next step on valid input', () => {
    render(<QuestionnaireWizard onComplete={vi.fn()} />)

    const stageButton = screen.getByLabelText('Startup')
    fireEvent.click(stageButton)

    const nextButton = screen.getByText('Next')
    fireEvent.click(nextButton)

    expect(screen.getByText('Company Size')).toBeInTheDocument()
  })
})
```

### Integration Tests

```typescript
describe('Playbook Generation Flow', () => {
  it('should generate playbook from questionnaire', async () => {
    const { result } = renderHook(() => useQuestionnaire())

    await act(async () => {
      await result.current.updateResponse('stage', 'startup')
      await result.current.updateResponse('company_size', '11-50')
      await result.current.submit()
    })

    expect(result.current.isComplete).toBe(true)
  })
})
```

---

**Next:** See [Data Flow](./data-flow.md) for detailed data flow diagrams.
