# Scaling Playbook Generator

A Next.js static site that generates structured business scaling playbooks based on questionnaire inputs, with Supabase for data persistence.

## 🚀 Overview

This project helps businesses create customized scaling playbooks through an intuitive multi-step questionnaire. The system analyzes your inputs and generates actionable playbooks containing executive summaries, organizational structure suggestions, KPI trackers, process checklists, and hiring roadmaps.

## ✨ Features

- **Multi-Step Questionnaire**: Collect business stage, company size, industry, revenue range, and growth goals
- **Form State Persistence**: Navigate between steps without losing progress
- **Dynamic Playbook Generation**: Rule-based logic with optional AI augmentation
- **Multiple Export Formats**: PDF, Markdown, and Notion-compatible formats
- **Data Persistence**: Supabase backend for storing responses and generated playbooks
- **Responsive UI**: Clean, modern interface that works on all devices
- **Extensible Architecture**: Modular design for easy customization and maintenance

## 🛠️ Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Backend**: Supabase (PostgreSQL database, authentication, real-time)
- **PDF Generation**: React-PDF or jsPDF
- **State Management**: React Context API / Zustand
- **Forms**: React Hook Form + Zod validation
- **Export**: Markdown generation, Notion API integration

## 📁 Project Structure

```
playbook-generator/
├── docs/                          # Design documentation
│   ├── architecture.md           # System architecture overview
│   ├── database-schema.md        # Supabase schema design
│   ├── api-design.md             # API endpoints and contracts
│   ├── components.md             # Component breakdown
│   └── data-flow.md              # Data flow diagrams
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (auth)/              # Auth-protected routes
│   │   ├── api/                 # API routes
│   │   ├── questionnaire/       # Multi-step form
│   │   ├── playbook/            # Generated playbook view
│   │   └── layout.tsx
│   ├── components/
│   │   ├── questionnaire/        # Form components
│   │   ├── playbook/            # Playbook display
│   │   ├── export/              # Export functionality
│   │   └── ui/                  # shadcn/ui components
│   ├── lib/
│   │   ├── supabase/            # Supabase client
│   │   ├── generators/          # Playbook generation logic
│   │   ├── exporters/           # Export handlers
│   │   └── utils.ts
│   ├── types/
│   │   ├── questionnaire.ts     # Form data types
│   │   ├── playbook.ts          # Playbook structure
│   │   └── database.ts          # DB schema types
│   └── hooks/
│       ├── use-questionnaire.ts # Form state management
│       └── use-playbook.ts      # Playbook operations
├── supabase/
│   ├── migrations/              # Database migrations
│   ├── functions/               # Edge functions (optional)
│   └── config.toml
├── public/                      # Static assets
├── next.config.ts
├── tailwind.config.ts
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ or 20+
- npm or yarn
- Supabase account

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd playbook-generator
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up Supabase**

Create a new project at [supabase.com](https://supabase.com):

```bash
# Run migrations
npx supabase db push

# Link to your project
npx supabase link --project-ref <your-project-ref>
```

4. **Configure environment variables**

Create `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

5. **Run development server**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📖 Usage

### Creating a Playbook

1. Navigate to the questionnaire
2. Complete each step:
   - Business Stage (Startup, Growth, Scale)
   - Company Size (1-10, 11-50, 51-200, 200+)
   - Industry (Tech, Retail, Services, etc.)
   - Revenue Range (optional)
   - Growth Goals (checkbox selection)
3. Submit to generate your playbook
4. View and export in your preferred format

### Export Options

- **PDF**: Formatted document with sections and styling
- **Markdown**: Raw .md file for documentation tools
- **Notion**: Direct export to Notion workspace

## 🏗️ Architecture

### System Components

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Next.js    │─────▶│  Supabase    │─────▶│  PostgreSQL │
│  Frontend   │      │  Client      │      │  Database   │
└─────────────┘      └──────────────┘      └─────────────┘
       │                                           │
       │                                           │
       ▼                                           ▼
┌─────────────┐                            ┌─────────────┐
│  Playbook   │                            │   Auth &    │
│  Generator  │                            │  RLS Policies│
└─────────────┘                            └─────────────┘
```

### Data Flow

1. **Input**: User completes questionnaire → Form state validated
2. **Storage**: Responses saved to Supabase `responses` table
3. **Generation**: Rule engine applies templates based on inputs
4. **Output**: Structured playbook saved to `playbooks` table
5. **Export**: Formatted for download (PDF/MD/Notion)

For detailed architecture, see [docs/architecture.md](docs/architecture.md)

## 🗄️ Database Schema

### Tables

- **`responses`**: Stores questionnaire submissions
- **`playbooks`**: Generated playbook content
- **`templates`**: Customizable playbook templates
- **`profiles`**: User preferences and settings

See [docs/database-schema.md](docs/database-schema.md) for complete schema.

## 🔌 API Endpoints

### Questionnaire
- `POST /api/questionnaire` - Submit responses
- `GET /api/questionnaire/:id` - Retrieve saved response

### Playbooks
- `POST /api/playbooks/generate` - Generate playbook
- `GET /api/playbooks/:id` - Retrieve playbook
- `GET /api/playbooks/:id/export` - Export playbook

See [docs/api-design.md](docs/api-design.md) for API documentation.

## 🧩 Key Components

### Questionnaire Flow
- `QuestionnaireWizard` - Multi-step form container
- `StepIndicator` - Progress tracking
- `FormStep` - Individual step components
- `FormPersistence` - Auto-save to localStorage/Supabase

### Playbook Display
- `PlaybookViewer` - Main playbook container
- `SectionRenderer` - Renders each playbook section
- `KPITable` - Interactive KPI tracker
- `Checklist` - Process checklist with checkboxes

### Export Handlers
- `PDFExporter` - PDF generation
- `MarkdownExporter` - MD file creation
- `NotionExporter` - Notion API integration

See [docs/components.md](docs/components.md) for component details.

## 🧪 Testing

```bash
# Unit tests
npm test

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e
```

## 📦 Deployment

### Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Environment Variables

Set in Vercel dashboard:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### Static Export

For fully static deployment:

```bash
npm run build
npm run export
```

## 🤝 Contributing

Contributions are welcome! Please:

1. Read the [architecture docs](docs/)
2. Check existing issues
3. Create a feature branch
4. Submit a PR with description

## 📝 License

MIT License - see LICENSE file for details

## 🔗 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [shadcn/ui Components](https://ui.shadcn.com)
- [Design Documents](./docs/)

## 🙋 Support

For issues, questions, or contributions, please open an issue on GitHub.

---

Built with ❤️ using Next.js and Supabase
